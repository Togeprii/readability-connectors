# Readability Connectors

Official Remote MCP connector manifests, agent skills, and brand icons for [Readability](https://readability.togeprii.com) (`https://readability-api.togeprii.com/mcp`).

Readability audits Markdown documents and linked PNG/JPEG diagrams for sentence clarity, jargon, structure, and diagram legibility using prepaid credits starting at `$5` for 200 audits (`https://readability-app.togeprii.com/`, zero subscriptions; `readability_balance` costs `0` credits).

## Quick Connect

### Claude Code Plugin (Free GitHub Marketplace)

```bash
claude plugin marketplace add Togeprii/readability-connectors
claude plugin install readability@togeprii-readability
```

### Custom Remote MCP URL (`claude.ai` and MCP-Compatible Clients)

Add a new custom remote MCP integration pointing to:

```text
https://readability-api.togeprii.com/mcp
```

Sign in with your Readability account via OAuth 2.1 when prompted. Revoke access anytime under **Connected Apps** at `https://readability-app.togeprii.com/`.

### Gemini CLI Extension

```bash
gemini extensions install https://github.com/Togeprii/readability-connectors
```

### OpenAI ChatGPT / Codex & Meta Muse

- OpenAI Agent Plugins `1.0.0` manifests live in `openai/plugin.json` and `openai/mcp.json` (light/dark `512x512` icons in `assets/`, onboarding skill in `skills/readability-audit/SKILL.md`).
- Meta Muse metadata lives in `muse/connector-metadata.json`.

## Links

- Documentation: `https://readability.togeprii.com/docs`
- Readability Console (Credits & Connected Apps): `https://readability-app.togeprii.com/`
- Privacy Policy: `https://readability.togeprii.com/privacy`
- Terms of Service: `https://readability.togeprii.com/terms`
- Support: `support@togeprii.com`
