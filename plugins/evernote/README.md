# Evernote

The Evernote MCP server connects your Evernote account to your AI tools, so they can work from the notes, documents, and files you've already collected. Search across years of captured material, edit and organize what's there, and file new work straight back into your notebooks.

## What you can do

- **Search by keyword or by meaning.** Use Evernote's search grammar to filter by notebook, tag, and date, or search semantically to surface notes by what they're about, even when you can't remember the words you used.
- **Find what you never typed.** Search reaches text inside scanned documents, photos, and images, and inside transcribed audio and video — so handwritten pages, whiteboard shots, receipts, and recorded meetings are all searchable alongside your written notes. Attached files can be downloaded and new ones uploaded.
- **Read, write, and edit real notes.** Fetch a note's full content, tags, and attachments; create new notes in the right notebook; update titles and bodies; and restore anything that ends up in the trash.
- **Keep your account organized.** Move notes between notebooks, add and remove tags, rename and re-parent tags, and create notebooks and Spaces as your work grows.
- **Manage tasks inside your notes.** Create tasks, update status and due dates, and find the ones you own or have been assigned, filtered by priority.

Everything happens inside your own account, under your existing permissions.

## Setup

The plugin registers the Evernote MCP server over Streamable HTTP:

```json
{
  "mcpServers": {
    "evernote": {
      "url": "https://mcp.evernote.com/mcp"
    }
  }
}
```

On first use your client opens an Evernote sign-in window. Approve access and the connection is saved — there are no API keys or tokens to manage.

To connect a client manually, use `https://mcp.evernote.com/mcp` as the remote MCP server URL. Setup instructions per client are at [dev.evernote.com/mcp](https://dev.evernote.com/mcp).

## Included

- `mcp.json`: the Evernote MCP server definition
- `assets/logo.svg`: marketplace logo
