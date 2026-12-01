# Evernote

Cursor plugin that connects agents to [Evernote](https://evernote.com) through Evernote's official remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

The Evernote MCP server connects your Evernote account to your AI tools, so they can work from the notes, documents, and files you've already collected. Search across years of captured material, edit and organize what's there, and file new work straight back into your notebooks.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **Evernote**.
3. Click **Install**, then sign in when the Evernote window opens.

Or run `/add-plugin evernote` in chat.

## MCP

```json
{
  "mcpServers": {
    "evernote": {
      "type": "http",
      "url": "https://mcp.evernote.com/mcp"
    }
  }
}
```

Auth is Evernote OAuth: on first use your client opens an Evernote sign-in window, you approve access, and the connection is saved. There are no API keys or tokens to manage. To connect a client manually, use `https://mcp.evernote.com/mcp` as the remote MCP server URL — setup instructions per client are at [dev.evernote.com/mcp](https://dev.evernote.com/mcp).

## Before you connect

You need an Evernote account. Free accounts include a trial of MCP access; once it ends, MCP requires a paid plan, including Teams and Enterprise. Some capabilities vary by plan, and on Business plans an administrator can restrict which scopes the integration is granted.

## What agents can do

- **Search by keyword or by meaning.** Use Evernote's search grammar to filter by notebook, tag, and date, or search semantically to surface notes by what they're about, even when you can't remember the words you used.
- **Find what you never typed.** Search reaches text inside scanned documents, photos, and images, and inside transcribed audio and video — so handwritten pages, whiteboard shots, receipts, and recorded meetings are all searchable alongside your written notes. Attached files can be downloaded and new ones uploaded.
- **Read, write, and edit real notes.** Fetch a note's full content, tags, and attachments; create new notes in the right notebook; update titles and bodies; and restore anything that ends up in the trash.
- **Keep your account organized.** Move notes between notebooks, add and remove tags, rename and re-parent tags, and create notebooks and Spaces as your work grows.
- **Manage tasks inside your notes.** Create tasks, update status and due dates, and find the ones you own or have been assigned, filtered by priority.

Everything happens inside your own account, under your existing permissions.

## Try asking

Evernote users connect an account they've often been building for years, then use it as the source their AI works from and the place its output lands.

**Find things you can't quite remember** — search by keyword, notebook, tag, or date, or semantically when you only recall the gist.

- "Find my notes about the ACME company onboarding and summarize what we agreed."
- "I wrote something about pricing objections a while back but I don't remember what I called it, find it."

**Search what you captured but never typed** — scanned documents, photos, handwriting, and transcribed audio and video are all searchable.

- "Find the receipt I scanned for the monitor and tell me what I paid."
- "What did we actually agree in the recorded client call last month?"

**Clean up and extend existing notes** — restructure rough capture into something usable, in place.

- "Turn my raw meeting notes from Tuesday into a structured summary with headings and owners."
- "Add the decisions from this conversation to my Q4 planning note."

**Synthesise across a notebook or tag** — read widely and surface themes, decisions, and open threads.

- "Read everything tagged #interviews and tell me which themes come up most often."

**Organize what's piled up** — move notes into the right notebooks, retag in bulk, tidy your tag tree.

- "Move everything tagged #2025-planning into my Archive notebook."

**Track tasks where the context lives** — create and update tasks inside the notes they belong to.

- "Add a task to my project note to follow up with the vendor by Friday."
- "What tasks are assigned to me and due this week?"

**Capture new work back into Evernote** — save the result of a conversation as a real note.

- "Save this plan as a new note called 'Q4 planning' in my Work notebook."

## Support and policies

- Publisher: Evernote — [evernote.com](https://evernote.com)
- Support: [help.evernote.com/hc/en-us/requests/new](https://help.evernote.com/hc/en-us/requests/new)
- Privacy policy: [evernote.com/privacy/policy](https://evernote.com/privacy/policy)
- Documentation: [dev.evernote.com/mcp](https://dev.evernote.com/mcp)
