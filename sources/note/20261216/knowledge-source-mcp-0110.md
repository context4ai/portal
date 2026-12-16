# Context 0.7.110: knowledge-source MCP

Excerpt (verbatim) from the public Context CHANGELOG, section "0.7.110 - 2026-12-13"
(https://github.com/context4ai/context/blob/main/CHANGELOG.md). The portal pins
`@c4a/context` and `@c4a/context-cli` 0.7.111 from 2026-12-16.

> The `context-inspect-search` Skill reads remote knowledge and code through any read-only knowledge-source MCP the host configures, not only one named `context-sourcegraph`. Its new reference `references/source-mcp.md` describes the shared operations, how to choose when several services are available (the host's preference; switch once only when a service is unreachable) and the Sourcegraph MCP parameters with examples; hosts can add supplements `source-mcp-*.md` in the same directory.

> Production without cloning still needs the Sourcegraph MCP (with `authorize_cli`) or `SOURCEGRAPH_URL` and `SOURCEGRAPH_API_TOKEN`; the `context` Skill, the routine update, the knowledge-updates guide and the source-update procedure now say to keep `local` and report the need for remote access otherwise.

Excerpt (verbatim) from `plugins/context/skills/context-inspect-search/references/source-mcp.md` at v0.7.111:

> A knowledge-source MCP is a read-only service that the host configures for remote reads of knowledge repositories and source code at a fixed commit. The host chooses its endpoint, credentials and server name; this Skill does not.
