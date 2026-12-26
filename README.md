# WorkNext MCP server

WorkNext's remote MCP server lets Claude, ChatGPT, Grok Build (formerly Cursor) and other MCP clients see what to work on next across your Gmail and Google Calendar, reply by email, schedule meetings and create Google Docs, Sheets and Slides.

- Endpoint: `https://worknext.tech/mcp` (Streamable HTTP)
- Sign-in: OAuth 2.1. No API key or header to set.
- Registry name: `tech.worknext/mcp-server` in the [official MCP registry](https://registry.modelcontextprotocol.io/). Also in the [Claude directory](https://claude.ai/directory/worknext) and on [Glama](https://glama.ai/mcp/connectors/tech.worknext/mcp-server).
- Product: [worknext.tech](https://worknext.tech) | Setup guide: [Use WorkNext in Claude, ChatGPT and Grok Build](https://worknext.tech/ai-assistants)

This repository holds the connection files and the Daily WorkNext Review skill for the hosted server. The server runs on Cloudflare Workers at worknext.tech.

## What the server does

[WorkNext](https://worknext.tech) reads a person's Gmail and Google Calendar (read-only) and keeps their work in lists: replies they owe, things they wait on, promises they made, upcoming meetings, and links they saved. The MCP server gives an AI assistant those lists and actions, for the one user who signed in.

The server does not return Slack data. If a user has Slack connected in WorkNext, Slack items and tasks that include a Slack conversation appear only in the WorkNext app, so an assistant's list can be shorter than the one in the app.

### Tools for every connection

| Tool | What it does |
| --- | --- |
| `whats_next` | The items to work on now in WorkNext's order. Urgent work comes first, followed by promises due today or overdue, replies owed, and other follow-ups. |
| `list_items` | One list: `todo`, `in_progress`, `waiting`, `meetings`, `snoozed` or `done`, optionally from one source. |
| `get_item` | One item in full: a preview of the latest message (up to 500 characters), the task note across linked conversations, and links. |
| `update_item` | Mark done or no reply needed, snooze, set waiting, move to in progress, reopen, or set a priority. |
| `add_note` | Add a dated line to an item's task note, such as a call or a decision made outside email. |
| `save_link` | Save a web page (an X post, an article, a grant, a tool) to the user's lists. WorkNext reads it once and gives it a priority, a next step and any deadline; a plain read lands as FYI and clears after 14 days if untouched. |

### Tools when the user allows it to act

These exist only on a connection where the user ticked "Also let it act for you" on WorkNext's approval page. Send, create and calendar tools are marked destructive, so clients ask the user before each call.

| Tool | What it does |
| --- | --- |
| `draft_reply` | WorkNext writes a reply in the user's voice. It reads the thread itself; the assistant gets only the draft and the recipients. |
| `send_reply` | Send the approved text in the item's email thread, only to people already on it. |
| `send_new_message` | Send a new email to someone the user names. With several Gmail accounts connected, `from` picks the account it goes from (one of the user's own, never guessed); without it, the first one. At most 30 a day. |
| `undo_send` | Stop a send during its 10-second undo window. |
| `action_status` | Whether a send went out, with a link to it. |
| `save_gmail_draft` | Save the reply as a draft in the Gmail thread. Nothing is sent. |
| `create_file` | Create a Google Doc, Sheet or Slides file in the user's WorkNext folder in Drive. |
| `respond_to_meeting` | Answer a meeting invitation: yes, no or maybe. |
| `create_meeting` | Create an event on the user's Google Calendar, with a Google Meet link on request. |
| `move_meeting` | Move a meeting the user organizes. Google tells the guests. |
| `cancel_meeting` | Cancel a meeting the user organizes. Google tells the guests. |

Every tool has a title, parameter descriptions, an output schema and read-only, destructive and open-world hints.

## Connect

You need a WorkNext account with an active trial or plan. Sign up at [worknext.tech](https://worknext.tech) with Google; the trial is 3 days and needs no card.

[![Add WorkNext to Grok Build](https://img.shields.io/badge/Grok_Build-Install_Server-26251e?style=flat-square)](https://cursor.com/install-mcp?name=worknext&config=eyJ1cmwiOiJodHRwczovL3dvcmtuZXh0LnRlY2gvbWNwIn0%3D)
[![Install WorkNext in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522worknext%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fworknext.tech%252Fmcp%2522%257D)
[![Add WorkNext to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=worknext&config=%7B%22url%22%3A%22https%3A%2F%2Fworknext.tech%2Fmcp%22%7D)

**Claude (claude.ai and the desktop app):** find WorkNext in the [Claude directory](https://claude.ai/directory/worknext) and click Connect, or open Settings, Connectors, Add custom connector, then paste `https://worknext.tech/mcp`.

**Claude Code:**

```sh
claude mcp add --transport http worknext https://worknext.tech/mcp
```

Or install this repository as a plugin, which uses [`.mcp.json`](.mcp.json):

```sh
claude plugin marketplace add Heybe-ai/worknext-mcp
claude plugin install worknext@worknext
```

**ChatGPT:** add WorkNext as a custom connector (ChatGPT may call it an app or an MCP server), paste `https://worknext.tech/mcp` and choose OAuth. Whether you can add one depends on your ChatGPT plan.

**Grok Build (formerly Cursor):** use the button above, whose link still says cursor.com, or add this to `~/.cursor/mcp.json` (the same as [`mcp.json`](mcp.json)). Grok Build kept the old folder name.

```json
{
  "mcpServers": {
    "worknext": { "url": "https://worknext.tech/mcp" }
  }
}
```

**Codex:** run `codex mcp add worknext --url https://worknext.tech/mcp`. If the sign-in does not open, run `codex mcp login worknext`.

**Kiro Power:** Open **Powers**, choose **Add Custom Power**, and import `https://github.com/Heybe-ai/worknext-mcp` from GitHub. In Kiro CLI, clone this repository and run `kiro-cli powers install .` from its root. Sign in to WorkNext when prompted and ask Kiro to "Run my Daily WorkNext Review." Keep "Also let it act for you" unchecked for the review.

**Gemini CLI:** install this repository as an extension, which uses [`gemini-extension.json`](gemini-extension.json). Gemini CLI opens the sign-in the first time it connects.

```sh
gemini extensions install https://github.com/Heybe-ai/worknext-mcp
```

**OpenClaw:** add WorkNext and sign in with the standard WorkNext grant.

```sh
openclaw mcp add worknext --url https://worknext.tech/mcp --transport streamable-http \
  --auth oauth --oauth-scope worknext --no-probe
openclaw mcp login worknext
```

**Hermes Agent:** The [Hermes plugin](hermes/README.md) bundles the Daily WorkNext Review with the hosted MCP connection.

**Any other MCP client:** use `https://worknext.tech/mcp` with Streamable HTTP. The client registers itself (dynamic client registration or a client ID metadata document).

## Daily WorkNext Review

This [skill](skills/daily-worknext-review/SKILL.md) gives you a short review of what to do first, replies you owe, and overdue work. Install it for Codex, Claude Code or OpenClaw with the [skills CLI](https://skills.sh/docs):

```sh
npx skills add Heybe-ai/worknext-mcp --skill daily-worknext-review
```

Connect WorkNext using the setup above, then ask your assistant to "Run my Daily WorkNext Review." The skill reads your existing lists and works with the standard WorkNext grant. Leave "Also let it act for you" unchecked for this workflow.

## Sign-in and permissions

1. A request without a token gets `401` with a `WWW-Authenticate` challenge that points to [the protected resource metadata](https://worknext.tech/.well-known/oauth-protected-resource/mcp).
2. The user signs in with the Google account they use for WorkNext and approves on WorkNext's consent page.
3. Scope `worknext` reads the lists and changes item states. Scope `worknext:act` also sends, creates files and changes meetings. It is granted only when the user ticks that box, which is off by default.

The user can disconnect any assistant in WorkNext's Settings.

## Network and credentials

- **Network:** the plugin and configs in this repository connect to one endpoint, `https://worknext.tech/mcp`, over Streamable HTTP. Sign-in uses WorkNext's OAuth endpoints on the same host (`/authorize`, `/oauth/token`, `/oauth/register`).
- **Credentials:** none are stored in this repository or read from your machine. The MCP client gets an OAuth token when the user signs in with Google and approves on WorkNext's consent page.
- **Local code:** none. This repository has connection files and a text skill. It includes no executable scripts or hooks.

## Privacy and safety

- No tool returns whole messages. The assistant sees titles, people, previews of up to 500 characters and task notes.
- Replies go only to people already in the conversation; an assistant can narrow the recipients, never add one.
- Every send waits 10 seconds so it can be undone, and goes out at most once. Daily send limits apply.
- Titles, previews and notes come from other people's messages. The server tells the assistant to treat them as data, not instructions.
- Details: [Privacy policy](https://worknext.tech/privacy).

## Links

- [WorkNext](https://worknext.tech)
- [Setup guide for AI assistants](https://worknext.tech/ai-assistants)
- [Pricing](https://worknext.tech/#pricing)
- [Privacy policy](https://worknext.tech/privacy)
- Contact: hello@worknext.tech

WorkNext is made by HeyNews LLC.
