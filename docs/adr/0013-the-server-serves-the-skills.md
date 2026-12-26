# The MCP server serves the skills, and the plugin only connects to it

ADR 0001 put the two skills (`stratz-analysis`, `hero-grid-builder`) in the plugin. They now live in `src/dota_analyst_mcp/skills/`, and the server serves them through MCP's Skills extension (`io.modelcontextprotocol/skills`, SEP-2640). Anyone who connects to the server gets the workflow along with the tools, including people who add only the connector URL. The skills name the server's tools, and now one deploy ships both, so they can't drift apart. The plugin keeps `.mcp.json`, its README and the marketplace listing. The rest of ADR 0001 stands: the skills are procedure only, and every Stratz call happens on the server.

The skills are in the server or the plugin, never both, because a skill in both can appear twice.

## Considered Options

- **Keep the skills in the plugin**: Anthropic's advice for skills that are the same for every user. They load without an approval and in more places, but connector-only users never get them, and a skill change and the tool change it describes reach users separately.
- **Both**: duplicates in the skill list, and two copies to keep equal.

## Consequences

- Skills load only where the client supports the extension: Claude Code 2.1.331 or later (2.1.347 for a claude.ai connector), and Claude chats on paid plans. They don't load in `claude -p` or the Agent SDK. Everywhere else, the server instructions and tool descriptions carry the workflow's discipline, as ADR 0001 intended.
- Claude may ask before it loads a skill, and asks again after a deploy changes the skill's files. Chats can take hours to notice a changed skill, and up to a day the first time.
- The server needs a sign-in, so the skills don't appear until the user connects.
- Clients read `merge_grid.py` (ADR 0006) from the server and need the user's approval to run it. The skill names it by its relative path, since `${CLAUDE_SKILL_DIR}` belongs to skills on disk.
- The Python SDK's skills API is provisional and may change in a minor release. `uv.lock` pins the version we deploy.
