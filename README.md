# Mindframes MCP server for presentations

A hosted MCP server that creates designed, on-brand presentations from Claude,
Codex and other MCP clients. Ask for a presentation, approve the credit cost in
your browser, and get slides laid out on your saved brand. Then export to
PowerPoint or PDF, write speaker notes, or share a link.

[Mindframes](https://www.mindframes.app) is a product of ConceptCraft AI.

- **Server URL:** `https://www.mindframes.app/mcp/presentations`
- **Transport:** Streamable HTTP, with OAuth sign-in
- **Runs on your machine:** nothing. No packages, no local server.
- **Plan:** included from the Mindframes Pro plan

## Connect

### Any MCP client that supports remote servers

Add the server URL and sign in to Mindframes when the client asks:

```json
{
  "mcpServers": {
    "mindframes": {
      "type": "http",
      "url": "https://www.mindframes.app/mcp/presentations"
    }
  }
}
```

### Claude

Open Settings, then Connectors, select **Add custom connector**, and enter the
server URL. Step-by-step guide:
https://www.mindframes.app/en/solutions/presentations-in-claude

### Claude Code and Codex (plugin)

```
/plugin install mindframes --marketplace conceptcraft/mindframes-plugin
```

Then run `/mcp`, pick **mindframes**, and approve the Mindframes sign-in and
consent screen. The bundled `connecting-mindframes` skill walks the agent
through it, and through what to do when authorization expires or a workspace
is wrong.

### ChatGPT

Mindframes in ChatGPT is available on request:
https://www.mindframes.app/en/solutions/presentations-in-chatgpt

## Example prompts

- "Create a 6-slide presentation on our Q3 product launch for the sales team."
- "List my five most recent Mindframes presentations."
- "Write speaker notes for the launch presentation."
- "Export the launch presentation as a PowerPoint file."

## Tools

| Tool | What it does |
| --- | --- |
| `list_workspaces` | Lists the workspaces you can use; every other call is scoped to one |
| `list_presentations` | Lists presentations in the workspace |
| `get_presentation` | Reads one presentation, its slides and its view and edit links |
| `get_templates` | Lists slide design templates |
| `get_generation_limits` | Shows your generation limits and usage |
| `generate_presentation` | Starts creating a presentation, after your approval in the browser |
| `get_generation_status` | Reports progress until the presentation is ready |
| `continue_presentation_approval` | Delivers a request you already approved |
| `edit_presentation` | Edits a saved presentation's slides, after your approval (available on request) |
| `get_presentation_edit_status` | Reports progress of an edit |
| `generate_speaker_notes` | Writes or rewrites speaker notes |
| `get_speaker_notes_status` | Reports progress of speaker notes |
| `set_speaker_notes` | Saves speaker notes you supply, word for word (free) |
| `export_presentation` | Returns a short-lived download link for an HTML, PDF or PowerPoint file |
| `update_visibility` | Sets who can open a presentation: you, your team, or anyone with the link |
| `open_mindframes_presentations` | Opens the Mindframes presentation viewer inside a host that supports MCP Apps |
| `create_presentation_studio_launch` | Prepares read-only Studio access for a presentation or a run in progress |

## You stay in control

- **Approval before spending.** Creating a presentation, editing slides and
  writing speaker notes use Mindframes credits from the selected workspace. You
  approve each new presentation and edit in your browser before it starts.
- **Free to read.** Reading, listing, setting your own speaker notes, exporting
  and sharing use no credits.
- **Two permissions.** Consent asks for exactly `presentations:read` and
  `presentations:write`. This server cannot reach your videos, brands, agents,
  recordings or billing.
- **Your data.** The server receives only what you ask your MCP client to pass
  to these tools: prompts, presentation content and choices.

## More than presentations

Mindframes also creates videos, microsites, articles, study sets, polls and
more, on the same brand. A second server, `https://www.mindframes.app/mcp`,
reaches all of it through six tools: it lists your workspaces, finds the tool
for a task, describes it, and runs it as a read, a change, or a paid action,
so your client can allow reading freely and ask before anything changes or
costs credits.

## What this repository contains

Two skills and one remote MCP server declaration, packaged as a plugin for
Claude and Codex. It runs no code on your machine and installs no packages.

- **`creating-presentations` skill:** teaches the agent the order of work: pick
  the workspace, start work once with a stable idempotency key, wait for the
  human approval it asks for, follow progress until the run finishes, and only
  then report success.
- **`connecting-mindframes` skill:** handles sign-in, workspace selection and
  authorization errors.

## Availability

- The MCP server is included from the Mindframes Pro plan. On the Free and
  Starter plans you can sign in and see which plan unlocks it.
- Editing slides by asking is available on request: contact us to turn it on
  for your workspace.

## Privacy and support

- Privacy policy: https://www.mindframes.app/en/privacy
- Terms of service: https://www.mindframes.app/en/terms
- Support: support@conceptcraft.ai

## License

Proprietary. Copyright (c) 2026 ConceptCraft AI. All rights reserved. See
[LICENSE](LICENSE).
