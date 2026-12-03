# VergabeMeister plugin

Skills and the MCP server connection for Google Antigravity (agy CLI and the Antigravity app).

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

```
agy plugin install https://github.com/krautdawg/vergabemeister-plugin/tree/main/antigravity/vergabemeister
```

Then open `/plugin`, expand `vergabemeister` under Installed and choose Sign in. You sign in with your VergabeMeister account. No account yet: https://app.vergabemeister.de/signup

The plugin connects to `https://mcp.vergabemeister.de/mcp`. Every change the assistant makes is logged and can be undone. Not covered: sending a bid to a buyer's portal, legal advice, and predictions of who will win.
