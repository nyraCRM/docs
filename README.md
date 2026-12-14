<div align="center">
  <img src="nyra-mark.svg" alt="" width="72" height="72" />
  <h1>Nyra Documentation</h1>
  <p><strong>The reference for Nyra — an open-source, relationship-first CRM.</strong></p>
  <p>
    <a href="https://nyracrm.github.io/docs/"><img alt="Read the documentation" src="https://img.shields.io/badge/Read_the_documentation-FF6B5B?style=for-the-badge&logoColor=white" /></a>
  </p>
</div>

---

## Start here

**[nyracrm.github.io/docs →](https://nyracrm.github.io/docs/)**

Nyra is a CRM for people who sell by talking to people. A lead only becomes an
opportunity once a real conversation has happened, and an AI assistant works the same
records a person does. The docs cover how that works in practice and how to run your own copy.

## What's in the guide

| Chapter | What it covers |
| --- | --- |
| [User guide](https://nyracrm.github.io/docs/) | Create a lead, record a follow-up, manage a deal, ask about one record, launch a sequence |
| [Record relationships](https://nyracrm.github.io/docs/relationships/) | Account → Contact → Opportunity, custom objects, lead conversion, where activity lives |
| [Self-host](https://nyracrm.github.io/docs/deploy/) | Run your own workspace, scheduled jobs, Vercel, verification and backups |
| [Integrations](https://nyracrm.github.io/docs/integrations/) | Google, Microsoft, enrichment providers, telephony, Xe, Ask Nyra |
| [API reference](https://nyracrm.github.io/docs/api/) | Every HTTP route, its method, credentials and request format |
| [Connect agents](https://nyracrm.github.io/docs/mcp/) | Grok Build, ChatGPT, Claude, Muse Code and Hermes Agent over MCP |
| [Webhooks](https://nyracrm.github.io/docs/hooks/) | Receive leads and provider events, deliver record changes |

The machine-readable contract is at
[`openapi.json`](https://nyracrm.github.io/docs/openapi.json) (OpenAPI 3.1).

## About this repository

This repo serves the published documentation site. It holds the built HTML, the stylesheet,
the fonts and the OpenAPI file — no build step runs here.

**The source of truth is the application repository**, in
[`nyraCRM/NyraCRM`](https://github.com/nyraCRM/NyraCRM):

- `sites/nyra-docs/content/` — the chapters, as HTML
- `sites/nyra-docs/build.py` — assembles them into the site
- `sites/nyra-docs/openapi.mjs` — the OpenAPI definition

To change the docs, edit the content there, run `python3 sites/nyra-docs/build.py`, and mirror
the regenerated `sites/nyra-docs/dist` into this repository. See
[CONTRIBUTING](https://github.com/nyraCRM/NyraCRM/blob/main/CONTRIBUTING.md) for the full workflow.

---

<p align="center">
  <a href="https://github.com/nyraCRM/NyraCRM">Application</a> ·
  <a href="https://nyracrm.github.io/docs/">Documentation</a> ·
  <a href="https://github.com/nyraCRM/NyraCRM/blob/main/LICENSE">Apache 2.0</a>
</p>
