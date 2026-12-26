# VergabeMeister plugin

VergabeMeister helps companies bid for public contracts in Germany. It finds and qualifies tenders, records requirements and deadlines with quotes from the documents, outlines the bid and checks what is missing before submission. The plugin brings ten skills and the connection to the VergabeMeister service.

**Deutsch:** Öffentliche Ausschreibungen finden, prüfen und das Angebot vollständig vorbereiten, direkt im KI-Assistenten.

## Skills

| Skill                     | Use it to                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| `qualify-tender`          | check whether a tender fits and get a bid, watch or skip recommendation  |
| `extract-requirements`    | record requirements and deadlines from the tender documents, with quotes |
| `draft-bid-outline`       | outline the bid from the requirements, award criteria and evidence       |
| `find-partners`           | find gaps a partner could close and companies that won similar tenders   |
| `deadline-pulse`          | see what needs attention today                                           |
| `submission-check`        | check what still stands between a case and submission                    |
| `profile-from-website`    | draft the company profile from the website                               |
| `fetch-vergabeunterlagen` | get the tender documents into a case, or upload them with provenance     |
| `fill-forms`              | fill the EEE (ESPD) and the buyer's Formblätter from the company profile |
| `track-procedure`         | bring a case up to date after Bieterfragen, new documents or changes     |

Ask in your own words, for example "Welche offenen IT-Ausschreibungen in Berlin passen zu uns?" or "What is still missing before we submit?". Your assistant picks the skill.

## How it works

1. **Your assistant reads, VergabeMeister keeps the data.** The model you already use reads the tender documents. VergabeMeister stores tenders, cases, requirements, deadlines and evidence.
2. **Every change is logged and can be undone.** High-impact steps ask you first.
3. **Quoted, not guessed.** Requirements and recommendations quote the notice or the documents verbatim, with the page.
4. **You decide and you submit.** The plugin never sends a bid to a buyer's portal.

## What the server's tools can do in your name

- **Change data:** create and change bid cases and their status, requirements, deadlines, tasks, evidence and its links, comments, records of communication, source updates, documents, filled forms, the EEE, submission packages and rules, the company and eligibility profiles, fit grades, saved searches and watches.
- **Delete or remove:** delete a saved search, stop watching a tender, dismiss a match or take that back, clear or overwrite earlier values, and undo a change, which removes a record that the change created. Changes are logged and most can be undone. Saved fit grades and marking a case submitted or leaving "ready to submit" cannot.
- **Send:** tools can lead VergabeMeister to email you, the case owner or your organization's admins (search alerts, watched tenders and procedure changes, deadline and evidence reminders, usage warnings). No tool emails buyers or anyone outside.
- **Fetch from other systems:** fetch a tender's documents from the buyer's portal into your case, and, if you ask, check them daily until the case is closed.
- **Visibility:** external partners already invited to a case can see it, including its status, requirements and deadlines, and may see its tasks, comments, communication records, documents and evidence. No tool invites anyone or changes roles or memberships.
- **Not possible:** no tool publishes anything publicly, makes a payment, or sends a bid. Fetching documents, filling forms and generating the EEE count against your plan's monthly allowance, and daily checks against its watch limit.

## Set up in OpenClaw

Install the plugin, then add the VergabeMeister server once and sign in:

```
openclaw mcp set vergabemeister '{"url":"https://mcp.vergabemeister.de/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login vergabemeister
```

The second command prints a link. Open it in your browser on the same computer, sign in with your VergabeMeister account and allow access. If OpenClaw runs on another machine, copy the code from the address your browser ends on and finish with `openclaw mcp login vergabemeister --code <code>`. The sign-in belongs to the whole OpenClaw installation, so by default every agent and everyone who can write to those agents works with this account.

## What you need

A VergabeMeister account. You sign in with it when you first connect the service.
