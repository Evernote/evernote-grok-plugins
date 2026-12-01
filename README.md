# Evernote plugins

Cursor plugin marketplace for Evernote. Plugins here connect agents to Evernote through Evernote's official remote [Model Context Protocol](https://modelcontextprotocol.io/) server, so they can search, read, and edit notes, attachments, and tasks.

## Plugins

| Plugin | What it does |
| --- | --- |
| [`evernote`](plugins/evernote) | Connect your Evernote account to search and edit your notes, create new ones, organize everything you've saved and bring your knowledge into every conversation. |

## Use this marketplace

The marketplace manifest is [`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json). Each entry maps a plugin name to its folder under `plugins/`:

```json
{
  "name": "evernote",
  "source": "./plugins/evernote",
  "description": "Connect your Evernote account to search and edit your notes…"
}
```

## Add a plugin

A plugin folder follows the layout used by [`cursor/plugins`](https://github.com/cursor/plugins):

```
plugins/<name>/
├── .cursor-plugin/plugin.json   # name, displayName, description, author, logo, keywords, category, tags
├── mcp.json                     # MCP servers, if any
├── README.md                    # install, auth, and what the agent can do
├── CHANGELOG.md                 # notable changes, newest first
├── LICENSE
└── assets/logo.png              # relative path, referenced from plugin.json
```

Then add the plugin to `.cursor-plugin/marketplace.json`. Plugin and marketplace manifests follow the schemas in [`cursor/plugins/schemas`](https://github.com/cursor/plugins/tree/main/schemas) — both reject unknown fields, so check a new manifest against `plugin.schema.json` before opening a PR.

## License

MIT. See each plugin's `LICENSE`.
