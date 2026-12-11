# WorkNext for Hermes

Run a Daily WorkNext Review in Hermes to see what to do first, who needs an answer, and what is overdue across Gmail, Slack, and Google Calendar.

## Connect WorkNext

Use Hermes 1.0.1 or later and a WorkNext account with an active trial or plan. After installing and enabling the plugin, run:

```sh
hermes mcp login worknext
```

Sign in with your WorkNext account. Leave **Also let it act for you** unchecked. The standard permission covers the review.

To use this as a review-only connection, merge these entries into your Hermes profile's `config.yaml`:

```yaml
plugins:
  mcp_tools:
    worknext:
      include: [whats_next, list_items, get_item]
tools:
  tool_search:
    enabled: "off"
```

The filter exposes the three review tools. The tool search setting shows their definitions directly to the model. If you use a separate profile for the review, apply the settings there.

Start a fresh chat and ask **Run my Daily WorkNext Review.** You can also preload the bundled skill in the CLI:

```sh
hermes chat --skills worknext:daily-worknext-review
```

Hermes asks for permission to run WorkNext tools. Review each request and approve only the reads you want to run. The three review tools are `whats_next`, `list_items`, and `get_item`.

## Data and permissions

The package sends WorkNext tool calls to `https://worknext.tech/mcp`. Hermes stores and refreshes the OAuth token. The tool results may include task titles, participants, previews, notes and source links. Hermes may include these results in requests to your selected model provider.

The hosted service supplies its tool list at runtime. The standard WorkNext grant can also change items and save links if you choose to expose those tools in Hermes. Sending messages, creating files and changing meetings require WorkNext's separate action permission. Hermes treats this server as untrusted and keeps its per-tool approval gate. Disconnect Hermes from WorkNext in WorkNext settings to revoke access.

The package consists of configuration and instructions. It ships no executable code, background tasks, credentials, or telemetry.

## Validate

```sh
hermes plugins validate ./hermes --install-deps
```
