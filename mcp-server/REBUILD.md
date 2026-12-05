# MCP server build output

The compiled entry point is `server-build/index.js` (TypeScript `outDir`).

Do not use `dist/` on this shared Grok Bot box. Box refreshes wipe any `/workspace` folder named `dist`, `build`, `out`, `coverage`, or `target`, which previously broke the live `user-promptwire-pkd` connector that pointed at `mcp-server/dist/index.js`.

## Rebuild

```bash
cd mcp-server
# npm ci   # only if node_modules is missing
npm run build
```

Confirm `server-build/index.js` exists. Point the MCP server `args` at:

`/workspace/PromptWire-MCP/mcp-server/server-build/index.js`

`server-build/` is gitignored, same as the old `dist/` output. After a box refresh, run the rebuild above and re-point the connector if needed.

The upstream module docs and API comments may still mention `mcp-server/dist/index.js` — that is the historical default, not the path this box should use.
