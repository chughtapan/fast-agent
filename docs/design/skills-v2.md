# Skills revision 2 in fast-agent

This branch uses the local editable package at `../progressive-disclosure-wg/sdk/python`. Keep both checkouts side by side and run `uv sync --locked --python 3.13`. The default remains the existing Skills client. For one revision 2 server, set the following in fast-agent configuration, replacing the command with the server's own executable.

```yaml
mcp:
  servers:
    shop:
      command: bookshop-server
      transport: stdio
      protocol_mode: modern
      skills_v2: true
```

The server and client must both advertise revision `"2"` of `io.modelcontextprotocol/skills`. The opt-in applies to the whole extension. Keep runtime Skills enabled. Use a separate aggregator per conversation for this prototype.

1. The ordinary catalog holds top-level tools. Skill summaries are shown through the existing Skills notice.
2. A first `read_mcp_skill` for a skill URI loads `skills/get` and verifies the Markdown against the manifest. Listing, retrieving a manifest alone, a companion read and a failed verification cannot open a tool window.
3. The next direct or programmatic tool catalog includes the verified window's definitions with their server namespace. Shared definitions are deduplicated. Conflicts fail closed. The host still applies its normal visibility filters and permission checks.
4. Invocation uses the original local name in `tools/call`. The SDK may log an unknown schema warning. The aggregator checks structured output against the skill schema. Reset, detachment and stale notifications invalidate the tool window.

Disk definition caching is disabled for these servers. Bearer-scoped requests do not receive this in-memory overlay. This prototype assumes a trusted single-principal connection and static tool definitions. Skill digests cover resource bytes. Tool definitions still depend on the server. A server must enforce authorization even when a client calls a known name directly.

## Verify

```sh
uv run --frozen pytest -q tests/integration/mcp_2026/test_sdk_skills.py tests/unit/fast_agent/skills/test_mcp_runtime_verification.py tests/unit/fast_agent/tools/test_mcp_skills_tool_ptc_and_direct.py
```

The sibling WAGS checkout includes the runnable AppWorld server, smoke test, and paired direct and programmatic comparisons in `disclosure/`.
