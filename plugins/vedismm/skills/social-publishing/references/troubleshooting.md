# Troubleshooting

- If a required tool is unavailable, stop before workflow execution and report the missing tool names with the minimum MCP contract version, `1.13.0`.
- If OAuth is required, complete the VediSMM OAuth flow for the MCP server; do not collect credentials in chat or local configuration.
- If a project or destination is missing, use `list_projects` or `list_destinations` for the current identity instead of guessing identifiers.
- If preflight reports blockers, revise the draft or media, create a new preflight, and display the new immutable summary.
- If a write is rejected because its approval is stale, consumed, or mismatched, do not retry it. Create a new preflight and request immediate confirmation for that exact result.
- If calendar readiness is unavailable while other tools work, reconnect the VediSMM MCP OAuth grant with `calendar:read`.
- If a copy is paused with `connection_paused`, open the affected post in VediSMM, check the account connection, and choose the exact copy and time. Verify any uncertain outcome in the social network before considering a new send.
- On `rss_conflict`, refresh the source list and version. Preview again before saving settings and renew approval. On `rss_duplicate`, locate the existing source. On `rss_empty`, wait for entries. On `rss_invalid`, review the feed, accounts, templates and timing without exposing the URL.
- For a CSV preview row error, check the original line number, destination access, date and time zone, and exact file names. The website import validates the table again and asks for confirmation before it schedules it.
