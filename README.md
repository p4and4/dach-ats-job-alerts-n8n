# DACH ATS Job Alerts für n8n

**Jeden Morgen neue Stellen deiner Zielkunden im Slack & Google Sheet — ohne Duplikate.**
*Daily DACH hiring alerts in Slack & Google Sheets — powered by [Apify DACH Jobs Feed](https://apify.com/p4and44/dach-ats-jobs-feed).*

Fertiger n8n-Workflow: [workflow/dach-ats-job-alerts.json](workflow/dach-ats-job-alerts.json) · Echte Beispieldaten (18 Stellen vom 22.12.2026): [examples/live-proof-sample.md](examples/live-proof-sample.md)
English n8n.io-ready version: [workflow/dach-ats-job-alerts-en.json](workflow/dach-ats-job-alerts-en.json)

![Beispiel für den täglichen DACH-Job-Alert im Slack](assets/slack-alert-preview.png)

## Für wen?
- **Personalberatungen:** sehen, welche Zielkunden gerade einstellen — direkt aus deren Bewerbermanagement-System.
- **B2B-Vertrieb:** Einstellungen als Kaufsignal (z. B. „sucht 3 Entwickler“ → braucht Tools/Dienstleister).

## Was abgedeckt ist (ehrlich)
**Unterstützte ATS:** Personio, softgarden, d.vinci, Recruitee, Teamtailor, SmartRecruiters, Greenhouse, Lever, Ashby.

**Nicht abgedeckt:** Workday, SuccessFactors, LinkedIn, StepStone, Xing. Nutzt dein Zielkunde eines davon, liefert der Workflow für ihn nichts.

## Setup in 15 Minuten (Deutsch)
1. **Apify-Konto** anlegen (Free Tier reicht zum Start) → Settings → API & Integrations → Token kopieren.
2. **n8n** → Workflows → *Import from File* → `workflow/dach-ats-job-alerts.json`.
3. Credential **Header Auth** anlegen: Name `Authorization`, Wert `Bearer DEIN_TOKEN` → im Node „Apify: DACH Jobs Feed abrufen“ auswählen.
4. Im selben Node `companyUrls` durch die Karriereseiten deiner Zielkunden ersetzen.
5. **Google Sheet** mit Tabellenblatt `Jobs` anlegen (Spaltenüberschriften siehe Sticky Note im Workflow) → im Sheets-Node Credential + Dokument wählen.
6. **Slack**-Credential + Channel in beiden Slack-Nodes wählen (auch „Slack: Fehler melden“).
7. Workflow-Einstellungen → *Error Workflow* → diesen Workflow wählen. Der eingebaute **Error Trigger** meldet Fehler dann im Slack — kein stilles Scheitern.
8. Einmal manuell ausführen, dann aktivieren. Der erste Lauf meldet alle offenen Stellen (Basis), danach nur Neues.

## Quick start (English)
1. Create an Apify account and copy your API token.
2. In n8n: *Import from File* → `workflow/dach-ats-job-alerts-en.json` (English version, all settings bundled in the *Configuration* node).
3. Add a Header Auth credential (`Authorization: Bearer YOUR_TOKEN`) to the Apify node and replace the example `companyUrls` in *Configuration* with your target companies' career pages.
4. Pick your Google Sheets document (sheet `Jobs`) and Slack channel (in both Slack nodes).
5. Set this workflow as its own *Error Workflow* so the Error Trigger posts failures to Slack.
6. Run once manually, then activate. First run = baseline, afterwards only new/changed postings.

## Kosten / Cost
Apify berechnet nur neue oder geänderte Stellen: ca. **0,002 USD pro Stelle** (Limit pro Lauf im Workflow: 0,50 USD). Für kleine Zielkundenlisten reicht meist das Apify Free Tier. n8n: eigene Instanz oder n8n Cloud.

## Lieber fertig eingerichtet? / Done for you
- **Setup in 48 h ab 350 €:** deine Zielkundenliste, dein Slack, dein Sheet — läuft in deinen eigenen Konten.
- **Optional Monitoring & Pflege: 249 €/Monat** (neue Zielkunden einpflegen, Fehler beheben).

Anfrage: [GitHub Issue öffnen](https://github.com/p4and4/dach-ats-job-alerts-n8n/issues/new?title=Setup-Anfrage) oder über das [Apify-Profil](https://apify.com/p4and44).

## Lizenz / License
MIT — siehe [LICENSE](LICENSE).

**Hinweis:** Unabhängiges Open-Source-Template — nicht verbunden mit oder unterstützt von Personio, softgarden, Apify, n8n oder Slack. Genannte Namen dienen nur der Beschreibung der Kompatibilität.

**Note:** Independent open-source template — not affiliated with or endorsed by Personio, softgarden, Apify, n8n, or Slack. Names are used only to describe compatibility.
