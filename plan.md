# OKFinance: Planning Spec (finance app + household paperwork archive)

Status: DRAFT v0.4 (2026-12-13). Collected from the Planning chat so a build chat can start from here. Jimmer's decisions are kept separate from suggestions, which are clearly labelled.

## 1. What it is
**OKFinance** is a self-hosted app on okcomputer that:
- digitises **all** household paperwork into a searchable archive of scans. Finance documents (payslips, pension statements, insurance) are one part, alongside everything else (school letters, medical, warranties, manuals, council and utility letters, certificates and so on);
- pulls in Starling bank data through its API (later phase);
- supports financial planning: pay history, pension contributions, spending and forecasts.

The archive and the finance features live in **one app**. The scope can be blurry, because the test is usefulness, not a tidy boundary. Many documents need nothing beyond **OCR and a summary**. Only some types (payslips, pension statements, policies) go on to figure extraction and planning features.

## 2. Decisions so far (stated by Jimmer)
- Name: **OKFinance**. Hosted on the home server (okcomputer), with secure backups.
- **Digitise all household paperwork, not just banking and finance.** Some documents need no follow-on action beyond OCR and a summary.
- **The archive is part of the same app** as the finance features. The scope can be blurry; it just has to be useful.
- **No per-person access restrictions.** Every document is visible to every user.
- **No Claude or other LLM on the actual data.** Claude writes the code; it never reads documents or transactions.
- **No GPU box** (ruled out on cost).
- **Capture mode:** the app opens the phone camera, Jimmer photographs each sheet (both sides), and the photos go straight to an unsorted archive on okcomputer. **Nothing is stored on the phone.** Sorting happens on okcomputer.
- Each document is assembled into its own PDF, a literal scan of every sheet in logical order.
- A digital, searchable history, where every result links back to the original scan.
- Example uses: summarise pension contributions, graph pay over time, look up the home insurance from 5 years ago.
- Will eventually connect to the Starling account through its API, also with no Claude on that data.
- Wants it for financial planning.
- **Storage:** the archive lives on the 1TB USB SSD shared with media for now; a dedicated disk comes later.
- **Off-site backup:** probably Google Drive (an existing account). Tentative.

## 3. Suggested architecture (not yet decided)
- **Archive engine:** Paperless-ngx in Docker on okcomputer, holding **all** household documents. It does local OCR (Tesseract), full-text search, correspondents, document types, tags and custom fields, plus a local auto-classifier and matching rules. It has an API that OKFinance calls.
- **One app, two layers inside it:** the archive layer (capture, OCR, sorting, search, summaries, reminders) serves every document. The finance layer reads finance-tagged documents and Starling data.
- **Access:** Tailscale-only (no Cloudflare exposure, given how sensitive the data is). HTTPS through a Tailscale certificate for okcomputer's ts.net name, which the browser needs before it will allow camera access. One shared household view with no per-user permissions, so logins only need to keep outsiders out.
- **Backups first:** encrypted off-site backups plus the Paperless document exporter. Test a restore before bulk scanning.
  - Suggested for Google Drive: restic with its rclone backend, so encryption happens on okcomputer and Drive only ever holds encrypted chunks (Google can't read the documents). Borg has no native Drive support, which is why restic is the better fit here.
  - Keep the restic password and rclone credentials somewhere other than okcomputer (e.g. a password manager). If the server dies with the only copy of the key, the backup can't be restored.
  - Watch Drive quota: the scan archive plus backup history counts against the account's storage.
- **Home page:** an OKFinance tile on the family apps launcher, with Scan, Search, Reminders, Pay & Pension, Spending and Planning views.

## 4. Capture mode (suggested design)
- An in-page camera using the browser's camera API (`getUserMedia`). Frames are grabbed into memory, so nothing goes to the camera roll. Avoid the `<input capture>` button, which can save copies to the gallery on some phones.
- Flow: New document → shoot front, back, next sheet → Done → upload as one batch → okcomputer builds one PDF in capture order → drops it into the Paperless consume folder, tagged as Inbox/unsorted.
- Optional at capture: a short typed note or document type. This is useful for documents where a summary matters.
- Request the camera's highest resolution. **Test OCR on small print early**, because live-view frames are lower resolution than native photos.
- Page edge detection, cropping and deskewing run server-side after upload, which keeps the phone side simple.
- No signal: fail and reshoot (recommended, matching the nothing-on-phone goal), rather than queueing on the device.

## 5. General documents: OCR and summaries (suggested, needs a decision)
Every document gets: OCR, full-text search, a title, date, correspondent, document type and tags (auto-suggested by Paperless's local classifier and matching rules, then confirmed when sorting), and a link to the scan.

**Summaries need a choice**, because a written summary of arbitrary documents is normally an LLM's job:
- **A. Metadata as the summary (no AI):** title + correspondent + type + date + key dates, plus the first lines of the text. Zero risk, available from day one.
- **B. Extractive summary (no LLM):** a classic algorithm (e.g. TextRank) picks the most representative sentences from the OCR text. It runs easily on okcomputer's CPU. The result is choppy but useful for long letters.
- **C. Small local LLM on CPU, overnight batch:** a 1–4B model via Ollama on okcomputer, with no GPU needed. It's slow (minutes per document), but that's fine as a nightly job. Summaries read better, but can contain errors, so they should be marked as auto-generated and always link to the scan. Data stays on okcomputer, consistent with the no-Claude rule. Check RAM headroom alongside Plex and Paperless.
- **D. Manual note:** a one-line summary typed at capture or sorting time, for the documents that matter.

Suggested: start with A + D, add B or C later if summaries prove worth it.

**Key-date extraction (no AI):** pattern-matching for "renewal date", "expires", "valid until", "due by" and dates in general. These feed reminders (e.g. warranty expiry, MOT, passport renewal, insurance renewal) for any document type, not just finance.

## 6. Extracting finance figures without Claude seeing data
- **Masked layouts:** a local script keeps known label words ("Gross Pay", "Tax Code", "Employer contribution") and replaces every other letter with X and every digit with 9. Jimmer checks the output by eye before sharing. Claude writes parsers against these.
- **Fake samples:** Claude generates realistic fake documents per template, including noisy OCR versions, for tests.
- **Self-checking parsers:** net = gross − deductions; year-to-date totals rise monthly and reset in April; each statement's opening balance matches the previous closing balance. Reports show only counts and reasons (e.g. "142/150 parsed; 6 failed YTD check; 2 unknown template").
- **Jimmer closes the loop:** he looks at real failures and describes them to Claude in words.
- **Claude Code isolation:** develop in a separate folder or container with the archive **not** mounted. Anything Claude Code reads or runs, including test output, goes to Anthropic. Jimmer runs the real harness outside the session and pastes back only the summary.
- Parsers write extracted values (period, gross, net, pension contributions) into Paperless custom fields through the API.

## 7. Starling integration (later phase, suggested)
- Starling developer API with a personal access token. Transactions include a `spendingCategory` field.
- Personal merchant rules layered on top: correct a payment once and the rule handles it from then on.
- Recurring payment and subscription detection, with price-rise alerts.
- Starling Spaces and savings goals feed into net worth.

## 8. Planning features with no AI (suggested)
- Pay over time, with each data point linking to its scan.
- Pension: contribution history from payslips and statements, plus a projection with sliders for contribution %, growth rate and retirement age.
- Cash-flow forecast for the next 90 days from payday and known recurring payments.
- Renewal reminders from policy dates ("shop around" alert 4 weeks before), comparing the renewal price with previous years' scanned policies.
- Tax-year summary: P60 checked against the sum of payslips.
- Scenario calculators, e.g. mortgage overpayment vs higher pension contributions.
- Net worth and goals over time.
- **Claude's role:** writes the UK tax, NI, pension allowance and salary-sacrifice rules and the scenario models into code. Rates live in a config file updated each April. Claude can also answer general questions with made-up or rounded figures, at Jimmer's discretion.
- The app does the maths, not the advising. Big decisions still deserve a regulated adviser, using the app's output.

## 9. Suggested build order
1. Paperless-ngx on okcomputer (Tailscale-only), plus encrypted backups and a test restore.
2. OKFinance capture mode → unsorted inbox → PDF per document.
3. Set up correspondents, document types, tags and matching rules; scan the backlog (all paperwork).
4. Summaries (option A + D first) and key-date reminders for all documents.
5. Masking script and fake samples; parsers per employer and pension provider, with self-checks.
6. Pay and pension dashboard linking to scans.
7. Starling connection, categorisation and recurring payment detection.
8. Forecasts, renewal alerts and scenario calculators.

## 10. Open questions
1. Summaries: which of options A–D (section 5)?
2. Does OKFinance replace the previously planned spending/budget app, or sit beside it? (Spending via Starling suggests it absorbs it.)
3. ~~Storage: keep the archive on the 1TB USB SSD shared with media, or add a dedicated disk?~~ **Answered 2026-12-13:** shared 1TB SSD for now, dedicated disk later.
4. ~~Off-site backup target: cloud bucket, a drive kept elsewhere, or both?~~ **Tentatively answered 2026-12-13:** Google Drive. Still open: whether to add a second copy (e.g. a drive kept elsewhere).
5. Who uses it day to day: just Jimmer, or Laura too? (Affects logins only; there are no per-person restrictions.)
6. Phone(s) to test capture quality on (iOS Safari vs Android Chrome behave differently).
7. Which document types first: payslips, pension statements, insurance, mortgage, P60s, or the general backlog?
8. Tech stack and repo: follow the existing home app pattern (okshopper, Drill Book); keep the repo private and free of any real data.

## 11. Decisions log
- 2026-12-13: Paperwork digitising planned; no LLM on data; Claude writes code only.
- 2026-12-13: GPU box ruled out.
- 2026-12-13: Capture mode with nothing stored on the phone; sorting on okcomputer.
- 2026-12-13: Defined as a separate finance app, with Starling API integration later and no Claude on data.
- 2026-12-13: Scope widened to all household paperwork; many documents need only OCR and a summary.
- 2026-12-13: Named OKFinance; the archive is part of the same app; the scope can be blurry, as long as it's useful.
- 2026-12-13: No per-person access restrictions on documents.
- 2026-12-13: Archive on the shared 1TB USB SSD for now; dedicated disk later.
- 2026-12-13: Off-site backup probably to Google Drive (tentative).
