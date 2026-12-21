# Agent lifecycle log and loop watchdog

The agent keeps an always-on, low-volume trail of connection events in `<agent binary>.log`
(for example `/usr/local/mesh_services/meshagent/meshagent.log`).

What is recorded: agent start (pid, build), each connection attempt (server URL, resolved
address, proxy in use), connect timeouts, control channel connected/disconnected, missed pongs,
network-change events, retry delays, and DNS lookups that did not complete.

Rotation: by default the log rotates at 512 KB and keeps one previous file (`.log` and `.log.1`).
Existing settings in `.msh` still apply: `maxLogSize`, `logRotate=<count>`, `logTruncate`.

## Loop watchdog (Linux)

A separate thread monitors the main event loop. If the loop stops responding for
`MESHAGENT_LOOP_WATCHDOG` seconds (default 300, `0` disables, minimum 30), the agent appends the
last 64 lifecycle events to the log, writes a line to syslog (`meshagent`), and exits with status
70 so that `Restart=on-failure` brings it back. Set the variable in a systemd drop-in:

    [Service]
    Environment=MESHAGENT_LOOP_WATCHDOG=300

## Reading the log when the agent is hung

The management channel cannot deliver anything while the loop is wedged, so the file on disk is
the source of truth. Read it from the host (`tail -n 100 meshagent.log`) or, once the agent has
been restarted, through the server.

## Send queue cap

Data a peer has not accepted yet is queued in memory per socket. A dead or stalled peer (for
example a half-open TCP connection after a link flap) used to let that queue grow without limit.
Each socket is now limited to 64 MiB of unsent data. When the limit is exceeded the socket is closed
and `Socket send queue exceeded ...` is written to the lifecycle log. Change the limit with the
`MESHAGENT_MAX_PENDING_SEND_MB` environment variable (`0` removes the limit).

A producer that ignores backpressure and writes more than the limit in one burst to a healthy but
slower peer will also be cut off, so very large transfers should respect `write()` returning `false`.
