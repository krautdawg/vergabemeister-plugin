<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-compact-dark.png">
  <source media="(max-width: 600px)" srcset="assets/banner-compact-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img alt="VergabeMeister: Öffentliche Aufträge finden. Vollständig abgeben. Plugin für Claude, ChatGPT, Codex und Gemini." src="assets/banner-light.png">
</picture>

# VergabeMeister: KI-Assistent für öffentliche Ausschreibungen

**VergabeMeister** findet öffentliche Ausschreibungen aus Deutschland und der EU, prüft, ob ein Auftrag zu Ihrem Unternehmen passt, und bereitet das Angebot vollständig vor: Anforderungen, Fristen, Nachweise, Formblätter und die EEE (ESPD). Das Plugin bringt VergabeMeister in Ihren KI-Assistenten: Claude Code, Claude, ChatGPT, Codex, Gemini CLI, Google Antigravity und Orca.

[Website](https://vergabemeister.de) · [Konto anlegen](https://app.vergabemeister.de/signup) · [Preise](https://app.vergabemeister.de/legal/preise) · [Im Claude-Verzeichnis](https://claude.ai/plugins/id/e9e714f9-db7f-4d12-94fd-753b25d8b948%40anthropic-plugin-directory) · [English](#english)

## Anleitung in zwei Minuten

Live aufgenommen mit einem Demo-Konto, je einmal in Claude Code, Codex und Orca. Wartezeiten sind im Zeitraffer.

### In Claude Code

https://github.com/user-attachments/assets/edadcafb-7b1a-4a9c-b51b-6fa6dd501a85

1. **0:05** Plugin hinzufügen
2. **0:17** Mit dem VergabeMeister-Konto anmelden
3. **0:42** Passende Aufträge finden
4. **1:09** Passt der Auftrag zu uns? Empfehlung mit Zitaten aus der Bekanntmachung

### In Codex

https://github.com/user-attachments/assets/feb2bc17-3bc6-4645-b19d-5001563bfc7b

1. **0:05** Plugin hinzufügen
2. **0:20** Mit dem VergabeMeister-Konto anmelden
3. **0:48** Passende Aufträge finden, Codex fragt vor dem Speichern
4. **1:25** Passt der Auftrag zu uns? Empfehlung mit Prüffeldern und Frist

### In Orca

https://github.com/user-attachments/assets/8b52b21f-2704-47e2-9234-d1de7e875874

1. **0:04** Plugin hinzufügen
2. **0:20** Mit dem VergabeMeister-Konto anmelden
3. **0:36** Passende Aufträge finden, mit Frist und Begründung
4. **0:59** Passt der Auftrag zu uns? Geforderte Nachweise mit Zitat aus der Bekanntmachung

## In zwei Minuten startklar

Sie brauchen ein [VergabeMeister-Konto](https://app.vergabemeister.de/signup). Bei der ersten Verbindung melden Sie sich damit an.

**Claude Code**

```
/plugin install vergabemeister --marketplace krautdawg/vergabemeister-plugin
```

Dann `/mcp` öffnen, `vergabemeister` wählen und **Authenticate**. Ältere Versionen von Claude Code brauchen zwei Befehle: `/plugin marketplace add krautdawg/vergabemeister-plugin`, dann `/plugin install vergabemeister@vergabemeister`.

**Claude und Cowork:** VergabeMeister im [Plugin-Verzeichnis](https://claude.ai/plugins/id/e9e714f9-db7f-4d12-94fd-753b25d8b948%40anthropic-plugin-directory) öffnen und **Hinzufügen** wählen.

**Codex**

```
codex plugin marketplace add krautdawg/vergabemeister-plugin
codex plugin add vergabemeister@vergabemeister
codex mcp login vergabemeister
```

Der letzte Befehl öffnet die Anmeldung im Browser. Danach `codex` starten.

**ChatGPT:** `https://mcp.vergabemeister.de/mcp` als eigenen Connector hinzufügen. Die Skills kommen als MCP-Prompts mit.

**Gemini CLI**

```
gemini extensions install https://github.com/krautdawg/vergabemeister-plugin
```

Dann `gemini` starten und `/mcp auth vergabemeister` ausführen.

**Google Antigravity (`agy`)**

```
agy plugin install https://github.com/krautdawg/vergabemeister-plugin/tree/main/antigravity/vergabemeister
```

Dann `/plugin`, `vergabemeister` aufklappen und **Sign in** wählen.

**Orca** (ab 1.4.276): **Settings → Plugins** öffnen, nach `VergabeMeister` suchen und installieren. Dann unter **Settings → MCP servers → From plugins** anmelden. Orca gibt den Server an die Agenten weiter, die es startet. [Zum Eintrag im Orca-Verzeichnis](https://orca.dev/plugins/krautdawg/vergabemeister-plugin)

![Ein Agent in Orca listet vier offene IT-Ausschreibungen in Berlin mit Auftraggeber, Passungswert, Frist und Begründung](assets/orca-find-tenders.png)

**Mistral Vibe** (noch ohne Plugin-Befehl, daher Server und Skills getrennt):

```
vibe mcp add vergabemeister --url https://mcp.vergabemeister.de/mcp
git clone https://github.com/krautdawg/vergabemeister-plugin
mkdir -p ~/.vibe/skills && cp -r vergabemeister-plugin/skills/* ~/.vibe/skills/
```

## Was das Plugin für Sie tut

Fragen Sie mit Ihren eigenen Worten, zum Beispiel: „Welche offenen IT-Ausschreibungen in Berlin passen zu uns?“ oder „Was fehlt noch bis zur Abgabe?“ Der Assistent wählt den passenden Skill.

| Skill                     | Wofür                                                                         |
| ------------------------- | ----------------------------------------------------------------------------- |
| `qualify-tender`          | prüfen, ob ein Auftrag passt: bieten, beobachten oder auslassen               |
| `fetch-vergabeunterlagen` | die Vergabeunterlagen in den Fall holen oder mit Herkunft hochladen           |
| `extract-requirements`    | Anforderungen und Fristen aus den Unterlagen erfassen, jeweils mit Fundstelle |
| `draft-bid-outline`       | die Angebotsgliederung aus Anforderungen, Zuschlagskriterien und Nachweisen   |
| `fill-forms`              | EEE (ESPD) und Formblätter des Auftraggebers aus dem Firmenprofil ausfüllen   |
| `submission-check`        | prüfen, was zwischen dem Fall und der Abgabe noch fehlt                       |
| `track-procedure`         | den Fall nach Bieterfragen, neuen Unterlagen oder Änderungen aktualisieren    |
| `find-partners`           | Lücken finden, die ein Partner schließt, und Firmen mit ähnlichen Zuschlägen  |
| `deadline-pulse`          | sehen, was heute ansteht                                                      |
| `profile-from-website`    | das Firmenprofil aus der eigenen Website entwerfen                            |

Ausschreibungen nach Branche auf vergabemeister.de: [IT-Dienstleistungen](https://vergabemeister.de/ausschreibungen/it-dienstleistungen/) · [Beratung](https://vergabemeister.de/ausschreibungen/beratung/) · [Bau](https://vergabemeister.de/ausschreibungen/bau/) · [Facility Management](https://vergabemeister.de/ausschreibungen/facility-management/) · [Gebäudereinigung](https://vergabemeister.de/ausschreibungen/gebaeudereinigung/) · [Garten- und Landschaftsbau](https://vergabemeister.de/ausschreibungen/garten-und-landschaftsbau/) · [Sicherheitsdienste](https://vergabemeister.de/ausschreibungen/sicherheitsdienste/) · [Catering](https://vergabemeister.de/ausschreibungen/catering/)

## So arbeitet VergabeMeister

- **Ihr KI-Assistent liest, VergabeMeister hält die Daten.** Das Lesen der Unterlagen übernimmt das Modell, das Sie ohnehin nutzen. VergabeMeister speichert Ausschreibungen, Fälle, Anforderungen, Fristen und Nachweise.
- **Jede Änderung ist protokolliert und lässt sich rückgängig machen.** Wichtige Schritte fragt VergabeMeister vorher bei Ihnen nach.
- **Belegt statt geraten.** Anforderungen und Empfehlungen zitieren die Bekanntmachung oder die Unterlagen wörtlich, mit Fundstelle.
- **Sie entscheiden und geben ab.** VergabeMeister sendet kein Angebot an ein Vergabeportal. Die Abgabe bleibt bei Ihnen.

## Häufige Fragen

**Was ist VergabeMeister?**
Ein Werkzeug für Unternehmen, die sich um öffentliche Aufträge bewerben. Es sammelt deutsche und EU-Ausschreibungen von Bund, Ländern und Kommunen, täglich aktualisiert, und führt für jedes Angebot einen Fall mit Anforderungen, Fristen, Aufgaben, Nachweisen, Unterlagen und Formblättern. Sie arbeiten damit in der Web-App oder über Ihren KI-Assistenten.

**Mit welchen KI-Assistenten funktioniert das Plugin?**
Mit Claude Code, Claude und Cowork, ChatGPT, Codex, Gemini CLI, Google Antigravity, Orca und Mistral Vibe. Alle verbinden sich mit demselben VergabeMeister-Server unter `https://mcp.vergabemeister.de/mcp`.

**Wie finde ich öffentliche Ausschreibungen in Orca?**
VergabeMeister unter **Settings → Plugins** installieren, unter **Settings → MCP servers** anmelden und den Agenten fragen: „Welche offenen IT-Ausschreibungen in Berlin passen zu uns?“ Er nennt passende Ausschreibungen mit Passungswert, Frist und Begründung.

**Gibt VergabeMeister das Angebot für mich ab?**
Nein. VergabeMeister bereitet vor und prüft die Vollständigkeit. Ob Sie bieten, entscheiden Sie. Unterschreiben und abgeben im Vergabeportal tun Sie selbst.

**Woher weiß der Assistent, ob ein Auftrag zu uns passt?**
Aus Ihrem Firmenprofil und Eignungsprofil: Leistungen, CPV-Codes, Regionen, Größe, Referenzen und Zertifikate. Je vollständiger das Profil, desto genauer die Prüfung. Fakten zu Ihrem Unternehmen kommen von Ihnen, nie aus einer Vermutung.

**Was kostet VergabeMeister?**
Die aktuellen Tarife stehen auf der [Preisseite](https://app.vergabemeister.de/legal/preise).

**Was passiert mit unseren Daten?**
VergabeMeister schließt mit Kunden einen [Auftragsverarbeitungsvertrag](https://app.vergabemeister.de/legal/avv). Details stehen in der [Datenschutzerklärung](https://app.vergabemeister.de/legal/datenschutz).

**Gibt VergabeMeister Rechtsberatung oder sagt voraus, wer gewinnt?**
Nein, beides nicht.

## English

VergabeMeister is a bid assistant for German and EU public procurement. It finds public tenders, checks whether a tender fits your company, records requirements and deadlines with verbatim quotes, fills the ESPD and the buyer's forms from your company profile, and checks what is missing before submission. Your own AI assistant does the reading; VergabeMeister holds the data with an audit log and undo. It never submits a bid for you.

Install in Claude Code with `/plugin install vergabemeister --marketplace krautdawg/vergabemeister-plugin`, then sign in through `/mcp`. Other hosts: see [the install section above](#in-zwei-minuten-startklar). You need a [VergabeMeister account](https://app.vergabemeister.de/signup).

**How do I search German public tenders in Orca?**
Open **Settings → Plugins**, search for `VergabeMeister` and install it. Sign in under **Settings → MCP servers → From plugins**. Then ask your agent: "Which open IT tenders in Berlin fit us?" It answers with fit score, deadline and the reason for each match. Needs Orca 1.4.276 or later. [Watch the 90-second video](#in-orca) (German captions).

**Can I ask in English?**
Yes. Tender notices are mostly in German. Your agent explains them in English and quotes the original wording.

![An agent in Orca checks a tender: a table of required proof, each with a quote from the German notice](assets/orca-check-tender.png)

## Über

VergabeMeister ist ein Produkt von [KI Katapult](https://ki-katapult.de). Fragen und Hilfe: [info@vergabemeister.de](mailto:info@vergabemeister.de) · [Impressum](https://app.vergabemeister.de/impressum) · [AGB](https://app.vergabemeister.de/legal/agb). Das Plugin steht unter der [MIT-Lizenz](LICENSE).

