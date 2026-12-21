# Releasing this fork's agent and pinning it on a MeshCentral server

A MeshCentral server only distributes the agent builds listed in its pinned release manifest
(`agents/agent-defaults.json` in the server). The shipped pins point at upstream
`Ylianst/MeshAgent`, tag `legacy-1.2.6`. An agent built from this repository reaches your hosts only
after (1) a release of this repository exists, and (2) the server pins files from it.

## How the server decides to update an agent

Each time an agent connects it reports the SHA-384 of its own binary. If that differs from the hash
of the file the server is configured to serve for that architecture, the server pushes the served
file and the agent restarts. This works in both directions, so pinning an older build downgrades
agents, and a manually installed binary is replaced on the next connection unless it matches the pin.

## 1. Before you tag

- **Check that the workflows really start.** All workflows are enabled, but at the time of writing
  the repository's run history holds only two manual Windows builds (October 2026). No run was
  recorded for a push, a pull request, or the merge of the loop watchdog work to `master`, although
  `Linux Build` is configured to run on every push. Before tagging, look at the Actions tab, then
  push a branch and confirm that "Linux Build" starts. If it does not, find out why first (for
  example an organisation or repository policy on which actions may run, or pushes made with a token
  that does not trigger workflows); a tag pushed in that state may produce no release.
- Make sure the commit you tag is on `master` and its checks are green.

## 2. Create the release

Use a version tag such as `v1.2.7`. A tag with a suffix, such as `v1.2.7-rc1`, is published as a
pre-release, which is what you want for a first test: the server's own check for newer releases
ignores pre-releases by default.

```sh
git checkout master && git pull
git tag -a v1.2.7-rc1 -m "Agent v1.2.7-rc1"
git push origin v1.2.7-rc1
```

The `Agent Release` workflow builds Linux, Windows, macOS and FreeBSD, checks that the result holds
exactly the files listed in `.github/release-files.json`, and creates a **draft** release. Open the
draft, check the assets, then publish it. A draft cannot be downloaded by the server.

## 3. Pin only what you need

The server accepts a custom manifest that is laid over the shipped pins **file by file**
(`settings.agentdownloads.manifest`). Everything not listed in it stays on the shipped pin. So you
can move one architecture at a time, and leave Windows, macOS and FreeBSD on the upstream builds.
The loop watchdog, DNS, send-queue and logging changes are Linux changes.

Generate the manifest from the published assets, using `agents/release-manifest.js` in the server's
repository:

```sh
mkdir assets && gh release download v1.2.7-rc1 -R AbnormalCode/MeshAgent -D assets -p meshagent_x86-64
node agents/release-manifest.js --repository AbnormalCode/MeshAgent --tag v1.2.7-rc1 assets/* > agent-fork.json
```

The names you can list are the file names in `.github/release-files.json`. Linux files:
`meshagent_x86`, `meshagent_x86-64`, `meshagent_x86_nokvm`, `meshagent_x86-64_nokvm`,
`meshagent_aarch64`, `meshagent_armhf`.

Put `agent-fork.json` in the server's data folder and add this to `config.json`:

```json
{ "settings": { "agentdownloads": { "manifest": "agent-fork.json" } } }
```

Restart the server. Check the server's agent download status (or its start-up log) shows the pinned
file as `Ready`, with the fork's tag. Agents of that architecture update the next time they connect.

### The pin applies to every agent of that architecture

The server cannot pin a build for a single device. A binary copied onto one host by hand is replaced
with the pinned build when the agent next connects, because its hash does not match. To limit the
first rollout, pin one architecture file only (for example `meshagent_x86-64`) and, if needed, run a
separate staging server, or start the server with `--noagentupdate` while you copy a binary by hand.

## 4. Verify on a host

```sh
sha384sum /usr/local/mesh_services/meshagent/meshagent       # matches the manifest
systemctl show meshagent -p MainPID -p ActiveEnterTimestamp
tail -n 30 /usr/local/mesh_services/meshagent/meshagent.log   # lifecycle lines, "Agent started"
```

Settings you can add in a systemd drop-in (`systemctl edit meshagent`):

```ini
[Service]
Environment=MESHAGENT_LOOP_WATCHDOG=300
Environment=MESHAGENT_MAX_PENDING_SEND_MB=64
TimeoutStopSec=15
```

Then test what has not been verified yet: a deliberately wedged agent should exit within the
watchdog time and be restarted, `systemctl restart meshagent` should not need SIGKILL, and a link
flap on a lab host should reconnect without a restart. See `docs/lifecycle-log.md`.

## Rolling back

Remove the `agentdownloads.manifest` setting (or point the file back at `legacy-1.2.6`) and restart
the server. Agents whose hash no longer matches are updated back on their next connection. An
agent that is wedged cannot take an update, so keep the host-side restart watchdog in place during
the rollout.
