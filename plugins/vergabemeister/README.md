# VergabeMeister plugin

Skills and the MCP server connection for Claude Code, Claude.ai, Codex, Google Antigravity, Gemini CLI and Mistral Vibe.

| Skill                     | Use it to                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| `qualify-tender`          | check whether a tender fits and get a bid, watch or skip recommendation  |
| `extract-requirements`    | record requirements and deadlines from the tender documents, with quotes |
| `draft-bid-outline`       | outline the bid from the requirements, award criteria and evidence       |
| `find-partners`           | find gaps a partner could close and describe the partner                 |
| `deadline-pulse`          | see what needs attention today                                           |
| `submission-check`        | check what still stands between a case and submission                    |
| `profile-from-website`    | draft the company profile from the website                               |
| `fetch-vergabeunterlagen` | get the tender documents into a case, or upload them with provenance     |
| `fill-forms`              | fill the EEE (ESPD) and the buyer's Formblätter from the company profile |
| `track-procedure`         | bring a case up to date after Bieterfragen, new documents or changes     |

## Install

Claude Code:

```
/plugin marketplace add krautdawg/vergabemeister-plugin
/plugin install vergabemeister@vergabemeister
```

Then run `/mcp`, pick `vergabemeister` and sign in with your VergabeMeister account. No account yet: https://app.vergabemeister.de/signup

Google Antigravity (`agy`):

```
agy plugin install https://github.com/krautdawg/vergabemeister-plugin/tree/main/antigravity/vergabemeister
```

Then `/plugin`, expand `vergabemeister` and choose Sign in.

Gemini CLI:

```
gemini extensions install https://github.com/krautdawg/vergabemeister-plugin
```

Then start `gemini`, run `/mcp auth vergabemeister` and sign in.

Mistral Vibe (no plugin install command yet, so the server and the skills go in separately):

```
vibe mcp add vergabemeister --url https://mcp.vergabemeister.de/mcp
git clone https://github.com/krautdawg/vergabemeister-plugin
mkdir -p ~/.vibe/skills && cp -r vergabemeister-plugin/skills/* ~/.vibe/skills/
```

`vibe mcp add` opens the browser to sign in.

Claude.ai, ChatGPT and Codex: add `https://mcp.vergabemeister.de/mcp` as a custom connector or MCP server. The skills come along as MCP prompts.

Local development: the plugin points at the live server. To test against your own stack, add a second server with `claude mcp add --transport http vergabemeister-local http://127.0.0.1:4100/mcp`.


