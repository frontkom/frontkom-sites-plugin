# Frontkom Sites plugin

Manifests for the [Frontkom Sites](https://sites.frontkom.io/about) connector, for
Claude and for ChatGPT/Codex. The server itself is hosted at
`https://sites.frontkom.io/mcp` and is not part of this repository.

| File | Read by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude |
| `plugin.json` | ChatGPT / Codex (agent-plugins.org); `mcp.json` is generated when packaging |

Both point at the same MCP endpoint, which authenticates with OAuth
(dynamic client registration, scope `frontkom:sites`). You need a Frontkom Sites
account with access to a site.

## Install

**Claude** — the plugin directory, or the Frontkom organization library.

**Claude Code**
```
/plugin marketplace add frontkom/frontkom-sites-plugin
/plugin install frontkom-sites@frontkom-sites-plugin
```

## Tools

Find sites and pages, read page content, create a page, describe an edit, open an
authenticated preview, publish, take a page offline again, and restore an earlier
version as a new draft. List, check and save the site's redirects.
Edits keep version history and never publish on their own.

## AI model

Page edits and new pages are written by another AI model, not by the assistant
you talk to: Frontkom Sites sends your request and the page content to Google's
Gemini models, or to OpenAI's GPT models where a site is set to use them.
Review content before you publish it.

## Packaging and submission

`scripts/package-plugin.mjs` and `docs/plugin/submission.md` in the private
app repository build the ChatGPT upload and document the review workflow.
Point the script at a checkout of this repository.
