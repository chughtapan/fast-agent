# Discover tools and resources through MCP skills

When fast-agent reads a skill, it can add the skill's tools, resources and
resource templates to the current conversation. For example, reading Bookshop's
shipping skill makes the order lookup and delivery date available. The refund
tool appears only after the agent reads the refunds skill.

This is an opt-in experiment with
[modelcontextprotocol/progressive-disclosure-wg#26](https://github.com/modelcontextprotocol/progressive-disclosure-wg/pull/26).
The `skills-v2` extra installs the Python extension from
[commit `5b235ea`](https://github.com/modelcontextprotocol/progressive-disclosure-wg/tree/5b235ea8a2b659dbed58623c0ad90d8060e442f9/sdk/python).
The default install uses the existing Skills client.

## Try Bookshop

From the root of this branch, use uv and Git to run the
[Bookshop server](../../examples/mcp/skills-v2/bookshop.py) and fast-agent
together. The test starts the server over stdio and needs no model or API key.

```sh
uv sync --locked --extra skills-v2 --python 3.13
uv run --locked --extra skills-v2 pytest -q tests/integration/mcp_2026/test_sdk_skills.py -k v2_disclosure
```

With a model configured, try the same server interactively.

```sh
uv run --locked --extra skills-v2 fast-agent go --config-path examples/mcp/skills-v2/fastagent.config.yaml --servers shop
```

Ask “Use the shipping skill to find out when order 123 arrives.” The example
server returns Friday.

## Enable revision 2 for a server

Set `skills_v2: true` on the server in `fastagent.config.yaml`. Keep MCP
skills enabled. The [example configuration](../../examples/mcp/skills-v2/fastagent.config.yaml)
uses the following settings.

```yaml
mcp:
  servers:
    shop:
      command: python
      args: [examples/mcp/skills-v2/bookshop.py]
      protocol_mode: modern
      skills_v2: true
```

Listing skills or fetching a manifest leaves the catalog alone. After
`read_mcp_skill` verifies `SKILL.md`, fast-agent exposes the definitions
returned by `skills/get`. Direct and programmatic calls share the same tools.
Reading both skills adds the shared lookup only once. Resetting the conversation
clears these definitions.

## Limits

Use a trusted server and a separate aggregator per conversation. File digests
cover the skill files. The server supplies the primitive definitions separately
and must authorize calls and reads. Requests with a bearer token do not use the
conversation's additional definitions. Disk caching of definitions is disabled
for servers configured with `skills_v2`.
