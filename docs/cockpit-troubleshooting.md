# cockpit troubleshooting

Read this when cockpit jams: MCP tools missing, 401/403 from the hub, nothing pops up,
or a group without topics.

- **`cockpit doctor` first** — end-to-end health check across node/auth/hub/bridge
  with prioritised actions (`--json` for machine consumption). It is the fastest
  route to the cause; the individual checks below are only needed when `doctor` does
  not help.
- *MCP tools missing / no channel:* is the node running?
  `curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:8787/mcp` (any response =
  node alive). Otherwise the next prompt suffices — a hook brings it back up itself,
  no session restart needed. Logs: `~/.config/cockpit/node.log`.
- *401 from the hub:* not (or no longer) logged in → `cockpit login --remote …`.
- *401/403 from the hub although the token is valid:* a long-running node can end up
  in a state where the hub rejects it while the same token passes by hand.
  `cockpit node restart` fixes it, no re-login needed.
- *Nothing pops up:* flag set (`clc` instead of `claude`)? The node only learns about
  a session from its first cockpit tool call (e.g. `status`).
- *Group visible but no topics:* GitHub identity not linked yet — do „Konto
  verknüpfen" in the cockpit web UI (see
  [`ONBOARDING.md#cockpit-channel`](ONBOARDING.md#cockpit-channel)).

When in doubt the plugin's `cockpit` skill is authoritative.
