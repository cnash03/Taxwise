# Taxwise
Full Stack LLMs semester long project

TaxWise is a desktop app that helps college students understand their U.S. federal taxes, with answers cited to official IRS publications. Chat can also answer Colorado individual income tax questions from official Colorado Department of Revenue documents. The build plan is in [docs/BUILD_PLAN.md](docs/BUILD_PLAN.md).

## Architecture

| Project | Role |
|---|---|
| `src/TaxWise.Shared` | DTOs shared by the API and the App (no dependencies) |
| `src/TaxWise.Core` | Pure domain code: calculator, chunk model, guardrails (no SDKs, no I/O) |
| `src/TaxWise.Rag` | Voyage client, Qdrant store, retriever, Claude answerer, prompts |
| `src/TaxWise.Ingestion` | Console app: download → parse → chunk → embed → upsert |
| `src/TaxWise.Api` | ASP.NET Core minimal API. **The only place API keys live.** |
| `src/TaxWise.App` | .NET MAUI Blazor Hybrid desktop app (Mac Catalyst / Windows). Talks to the API over HTTP. |
| `tests/*` | xUnit tests |
| `eval/TaxWise.Eval` | Gold-set evaluation runner |

Dependencies point one way: `Shared ← Core ← Rag ← {Api, Ingestion, Eval}`. `App` depends only on `Shared`.

```mermaid
flowchart LR
    subgraph Desktop["Desktop App (.NET MAUI Blazor Hybrid)"]
        UI["Chat · Explain my form · Calculator · Quizzes"]
    end
    subgraph Azure["TaxWise.Api (Azure App Service)"]
        API["Minimal API + guardrails<br/>(citation validator, dollar guardrail, rerank threshold)"]
        CALC["TaxCalculator<br/>(pure C#, IRS constants)"]
    end
    IRS["IRS PDFs<br/>(irs.gov)"] -->|"download · parse (PdfPig) · chunk"| ING["TaxWise.Ingestion"]
    ING -->|"embed (voyage-3.5)"| VOY["Voyage AI<br/>embed + rerank-2.5"]
    ING -->|upsert| QD[("Qdrant<br/>collection taxwise")]
    UI -->|HTTPS, no keys| API
    API -->|"query embed → top 8 → rerank → top 4"| VOY
    API -->|filter on taxYear| QD
    API -->|"passages + question"| CL["Claude claude-opus-5-5<br/>(Anthropic C# SDK)"]
    API --> CALC
    API -->|"302 to page PDF"| IRS
```

## Setup (macOS)

On Windows or Linux, or if you're new to the project, follow [docs/SETUP.md](docs/SETUP.md) instead.

1. **.NET 10 SDK:** `brew install --cask dotnet-sdk` (asks for your password).
2. **MAUI workload** (only needed for the App): `sudo dotnet workload install maui`.
3. **Xcode** (only needed for the App on Mac Catalyst): install it from the App Store, then run `sudo xcode-select -s /Applications/Xcode.app` and open Xcode once to accept the license.
4. **Docker Desktop**, for the local Qdrant vector store.
5. **Secrets** (from Phase 1 on), via user-secrets. The API and Ingestion share one secrets store (`UserSecretsId` `taxwise-dev`), so set each key once. Never commit keys:
   ```
   dotnet user-secrets --project src/TaxWise.Api set ANTHROPIC_API_KEY <key>
   dotnet user-secrets --project src/TaxWise.Api set Voyage:ApiKey <key>
   ```
   Turn on GitHub secret scanning and push protection in the repo settings (Settings → Code security).

## Run

**Just want to try the App on a Mac?** Download `TaxWise.dmg` from the [latest release](https://github.com/cnash03/Taxwise/releases/latest), open it and drag TaxWise into Applications. It's already connected to the deployed API, so nothing else needs installing. The app isn't signed, so macOS blocks it the first time: open it once and click **Done**, then go to **System Settings → Privacy & Security** and click **Open Anyway** (on macOS 14 and older, right-click → **Open** also works).

**On Windows, or want to build it yourself?** If you're not a developer, skip Docker, ingestion, the API and the keys. Install the .NET 10 SDK and the MAUI workload. On a Mac, also install Xcode (steps 1–3 above). On Windows, use the installer from https://dotnet.microsoft.com/download/dotnet/10.0 and run `dotnet workload install maui` in a terminal opened as Administrator ([docs/SETUP.md](docs/SETUP.md) §1). Then point the App at the deployed API by following [docs/DEPLOY.md §4](docs/DEPLOY.md#4-run-your-local-app-against-the-deployed-api).

To run everything locally:

```bash
docker compose up -d                                         # Qdrant on :6333 (REST/dashboard) and :6334 (gRPC)
dotnet run --project src/TaxWise.Ingestion -- --download --spot-check   # first time only: load the source documents into Qdrant (needs the keys)
dotnet run --project src/TaxWise.Api --launch-profile http   # API on http://localhost:5080 (GET /health)
dotnet build src/TaxWise.App -t:Run -f net10.0-maccatalyst   # desktop app on macOS (needs Xcode); green dot = API is up
dotnet build src/TaxWise.App -t:Run -f net10.0-windows10.0.19041.0   # desktop app on Windows
```

The App reads `ApiBaseUrl` from `src/TaxWise.App/appsettings.json` (default `http://localhost:5080`).

If the App build fails with *"This version of .NET for MacCatalyst requires Xcode 27.1"* and you have a newer Xcode, add `-p:ValidateXcodeVersion=false` to the App command.

## Ask a question (chat)

The **Ask a question** page sends `POST /api/ask` and shows cited answers:

- Each paragraph has numbered citation chips (`1 · Pub 970 · Ch. 1 · p. 5 · TY 2025`). Click one to see the IRS passage in the right-hand panel with the quoted sentence highlighted, then **Open page N in the PDF**.
- **Plain-language mode** (header toggle, remembered between launches) asks Claude for simpler wording from the same passages. In that mode, tax terms get hover definitions from [`data/glossary.json`](data/glossary.json). Those definitions are written and reviewed by people, not generated. Set `reviewed: true` on each entry after checking it against its `chunkId`.
- The **Tax year** picker defaults to 2025 for chat. Years without their full IRS guides show a banner naming the Rev. Proc. the answers rely on.
- **Quiz me on …** passes the chat's cited chunk IDs to the quizzes page (Phase 6).
- **Compare with a plain chatbot** (header toggle, remembered) also sends each question to `POST /api/ask/baseline`: the same model with no retrieval, the chatbot the eval's `--mode baseline` measures. The two answers appear side by side, each with its own loading and error state. The plain chatbot's column is labelled *"Plain chatbot — no sources, may be wrong or out of date"* and has no citations. Each compared question counts twice against the per-IP limit. See [DECISIONS.md](DECISIONS.md) #21.
- **Federal or Colorado.** The **Taxes** selector in the header (remembered) switches chat between federal questions (IRS publications) and Colorado individual income tax questions (Colorado Department of Revenue documents). Colorado answers go through the same rerank threshold, citation validator and disclaimer, and their chips read `1 · Colorado DOR · DR 0104 Book · p. 4 · TY 2025`. With Colorado chosen, the tax year is fixed to the year the DOR documents cover (2025), and the plain-chatbot comparison and **Quiz me** are off. The request is `POST /api/ask` with `"jurisdiction": "CO"`; leaving it out means federal (`"US"`), so older clients keep working. See [DECISIONS.md](DECISIONS.md) #23.
- **Voice input:** press the microphone button next to the question box (or Tab to it and press Space) and speak your question. The words appear in the box as you talk. Listening stops after a 4-second pause or when you press the button again, and the box stays editable so you can fix the text before pressing **Ask**. Nothing is sent until you do. The first time, macOS asks to allow **Microphone** and **Speech Recognition** for TaxWise. If you said no, turn them back on in System Settings → Privacy & Security. Recognition runs on the computer (Apple's on-device recognizer on a Mac, Windows speech recognition on Windows): no audio or text leaves it, and the transcript is never logged. See [DECISIONS.md](DECISIONS.md) #22.

## Explain my form

The **Explain my form** page walks through a sample W-2 and 1098-T, or the student's own uploaded PDF, one box at a time:

- The sample boxes, their values and where each one goes (`goesTo`) are in [`data/forms/`](data/forms). A person checks each `goesTo` against the TY2025 instructions. The model explains the mapping but never decides it, and the API always returns `goesTo` from the data.
- Clicking a box sends `POST /api/forms/explain` (`{ form, boxId, plainLanguage }`). The API searches only that box's `sourceDocs` with its `retrievalQuery`, refuses below the rerank threshold without calling Claude, and runs the same citation validator as chat. Explanations are cached in memory per form, box and mode.
- `GET /api/forms/{w2|1098t}` returns a sample. Set `Forms:Directory` when the API runs outside the repo.
- **Upload mine** sends a W-2 or 1098-T PDF (up to 5 MB) as the raw body of `POST /api/forms/upload` (`Content-Type: application/pdf`). The API reads the text layer with PdfPig, asks Claude for the box values with a JSON schema, and copies them onto the reviewed sample. Labels, `goesTo` and retrieval queries all come from the sample, and boxes the sample doesn't have are left out, so clicking a box uses `/api/forms/explain` unchanged. The PDF stays in memory and is never saved. Box values and PDF text are never logged, Claude is told not to copy the SSN, and SSN-shaped text is masked anyway. Scans and photos (no text layer) get a clear error, since there's no OCR. See [DECISIONS.md](DECISIONS.md) #17.
- The page stays on tax year 2025 until the IRS releases the 2026 form instructions. Uploaded forms for other years are turned away for the same reason.

## Scenario calculator

The **Scenario calculator** page estimates a federal refund or amount owed from one W-2 (wages, withholding, filing status, dependent or not):

- All the math is in `TaxWise.Core/Calculator` (pure, `decimal` only). Each tax year is one file (`TaxYear2025.cs`, `TaxYear2026.cs`, `TaxYear2027.cs`). Every constant cites its IRS source in a comment. To add a year, add a file.
- Taxable income under $100,000 uses the **Tax Table method**: the brackets are applied to the midpoint of the $50 row and the result is rounded to the dollar, the way the IRS builds the table. At $100,000 and up it uses the Tax Computation Worksheet formula. TY2025 is checked against every row of the official 2025 Tax Table ([`tests/TaxWise.Core.Tests/Calculator/Data/tax-table-2025.csv`](tests/TaxWise.Core.Tests/Calculator/Data/tax-table-2025.csv)). The 2026 and 2027 tables aren't published yet, so those results are labelled **Estimate**.
- `POST /api/calculator` returns the step table plus a short explanation from Claude, cited to the year's IRS passages. Claude only gets the finished numbers. The **dollar guardrail** rejects any explanation with a dollar amount that isn't in the calculation. A rejected explanation is retried once; if the retry fails too, the page shows a canned explanation built from the numbers.
- **Compare years** (header toggle) calls `POST /api/calculator/compare`, which runs the same inputs for 2025, 2026 and 2027 and returns numbers only, with no Claude call.
- Not included: credits, the 2025–2028 tip and overtime deductions, other income and itemized deductions. The page says so under every result.

## Learning quizzes

The **Learning quizzes** page turns what you asked about in chat into multiple-choice questions:

- After each chat answer, the App saves the chunk IDs it cited under a **topic**: the section of the first cited passage, e.g. "Tax-Free Scholarships and Fellowship Grants". Topics are grouped by tax year and saved as JSON (`quiz-history.json` in the App's data folder), so they survive restarts. Each topic keeps its 10 most recently cited chunks.
- Open the page from the menu to see your saved topics, or press **Quiz me on …** under a chat answer.
- `POST /api/quiz` (`{ topic, chunkIds[] (≤10), taxYear, plainLanguage, count = 5 }`) looks up the cited chunks. If there are fewer than `count`, it fills up from the reranked passages for the topic text. Then it makes one Claude call per passage, at most 5 at a time.
- Every question is checked: 4 distinct options, a correct index from 0 to 3, and a quote that appears in the passage. A failing question is regenerated once and then dropped, so a quiz can have fewer than 5 questions.
- After you answer, a feedback card shows whether you were right, the explanation and a citation chip that opens the passage with the quoted sentence highlighted. The last screen shows your score.

## Evaluation

The gold set, [`eval/gold.jsonl`](eval/gold.jsonl), has 52 questions:
- 34 in-scope questions across the five personas (W-2 first-timer, scholarship, dependent, gig, international).
- 6 year-specific questions (TY2026 and TY2027).
- 2 year-trap questions, which ask about 2027 while 2025 is selected.
- 10 out-of-scope questions.

Each question names its expected document and PDF pages. Each `goldAnswer` is drafted from the cited pages (`goldStatus: draft`). A person checks it against the publication and sets `goldStatus` to `approved`. Only approved answers are judged.

```bash
dotnet run --project eval/TaxWise.Eval -- --mode taxwise    # the real pipeline: retrieve → Claude → validate
dotnet run --project eval/TaxWise.Eval -- --mode baseline   # same model, no retrieval
dotnet run --project eval/TaxWise.Eval -- --rejudge eval/results/<date>-taxwise.json   # judge newly written gold answers only
```

Options: `--only q01,q08`, `--limit N` (both write a `-smoke` report), `--concurrency N` (default 3), `--judge-model`.

- The runner uses the API's `appsettings.json` and the shared `taxwise-dev` user secrets, and needs Qdrant running.
- Each question runs **once with the rerank threshold off**. The `MinRerankScore` sweep over {0.2, 0.3, 0.35, 0.4, 0.5} is scored afterwards from the saved top scores.
- The chosen threshold refuses the most out-of-scope questions while wrongly refusing at most 10% of in-scope ones.
- **Metrics:**
  - hit@4: a top-4 chunk is from an expected doc and within ±1 page of an expected page.
  - Citation validity: the passage ID is real and the quote is found, counted before the validator drops anything.
  - Answer correctness: judged by `claude-sonnet-5-5`, with 10 verdicts listed for a human spot-check.
  - Refusal recall and precision.
- Reports go to `eval/results/YYYY-MM-DD-{mode}.md` and `.json`.

**Results, 2026-11-12** ([taxwise](eval/results/2026-11-12-taxwise.md), [baseline](eval/results/2026-11-12-baseline.md)):

| | TaxWise | Plain chatbot (same model, no retrieval) |
|---|---|---|
| Retrieval hit@4 | 95% (38/40) | – |
| Citation validity (before the validator) | 100% (262/262) | – |
| Out-of-scope and year-trap questions refused | 100% (12/12) | 8.3% (1/12) |
| In-scope questions wrongly refused | 2.5% (1/40) | 0% |
| Answer correctness (judge: `claude-sonnet-5-5`) | 80% correct (32/40), 6 partial, 1 incorrect, 1 refused | 90% correct (36/40), 1 partial, 3 incorrect |
| TY2027 questions correct | 3/3 | 0/3 (says the 2027 amounts aren't published) |

`MinRerankScore` is **0.50**: 9 of the 12 out-of-scope questions are refused without calling Claude (DECISIONS #14). For "2027 standard deduction" with 2025 selected, the plain chatbot said the 2027 amounts weren't published yet, though Rev. Proc. 2026-35 came out on Nov 5. TaxWise refused.

## Ingest the source documents

The sources are listed in [`data/sources/manifest.json`](data/sources/manifest.json). The PDFs download to `data/sources/pdf/` (gitignored).

```bash
dotnet run --project src/TaxWise.Ingestion -- --download --dry-run   # download, parse, chunk, write ingest-report.json (no keys needed)
dotnet run --project src/TaxWise.Ingestion -- --spot-check           # embed with Voyage, upsert into Qdrant, run the acceptance searches
```

Options: `--only <docId>`, `--year <2025|2026|2027>`, `--recreate` (drop the collection first), `--spot-check-only`, `--qdrant-host <h> --qdrant-api-key <k>` (Qdrant Cloud).

- **Edition check.** Each run prints the tax year read from each PDF's cover (or, for a Rev. Proc., from its section heading). A mismatch stops the run before anything is embedded. `irs.gov/pub/irs-pdf/` always serves the newest edition, so when the IRS posts a new year, point the manifest at the `irs-prior/` copy. The W-2/W-3 and 1098-E/T instructions already point there. A guide revised in place, with no tax year on its cover (the Colorado Individual Income Tax Guide), names its `edition` in the manifest ("Revised January 2026"), and the check looks for that text instead.
- **Colorado documents.** Manifest entries with `"jurisdiction": "CO"` are Colorado DOR documents; their chunks get `jurisdiction: CO` in Qdrant. Entries without the field are federal, and so are points ingested before the field existed. `firstPage`/`lastPage` limit a PDF to its instruction pages (the DR 0104 Book's tax table and fill-in forms are skipped). To load or refresh only Colorado: `--only co-dr0104` and `--only co-guide`. **Deploy the API from this code before loading Colorado into Qdrant Cloud**: older API builds don't filter on jurisdiction and would cite Colorado documents in federal answers.
- **Changed files.** The manifest stores each PDF's sha256. If a re-download doesn't match, the run stops so a human can check the new edition.
- **Re-runs are idempotent.** Point ids derive from the chunk id, and each (document, year) is replaced as a whole, so re-running never duplicates or leaves stale chunks.
- **Sanity check.** `data/sources/ingest-report.json` has chunk counts per document, average size, and the 10 shortest and longest chunks.
- **Voyage rate limits.** A Voyage account without a payment method is capped at 3 requests and 10K tokens per minute, which can't fit even one embedding batch. Add a payment method in the Voyage dashboard; the free token allowance still applies.

## Deploy and demo

- [docs/DEPLOY.md](docs/DEPLOY.md): Qdrant Cloud ingestion, Azure App Service publish and settings, and the Release App builds for macOS and Windows (`appsettings.Release.json` points them at Azure). It also covers running your local App against the deployed API (§4), shipping API changes (§5) and getting Azure access (§6).
- [docs/demo-script.md](docs/demo-script.md): the 4-minute demo rehearsal checklist.
- The deployed API ships the manifest and sample forms but not the PDFs. `GET /api/sources/{docId}/pdf` redirects to the manifest URL (irs.gov or tax.colorado.gov) when the file isn't on the server.
- The sidebar footer lists the knowledge base from `GET /api/knowledge-base`. **About & disclaimer** links IRS Free File and VITA.

## Known limitations

- **Federal, plus Colorado chat, for students.** TaxWise covers W-2, scholarship, dependent, simple gig and international-student questions. It refuses other states' rules, crypto, business depreciation and anything else its sources don't cover.
- **Colorado is chat only, for TY2025.** The Scenario calculator, Explain my form, quizzes and the plain-chatbot comparison are federal only. Colorado chat uses two DOR documents (the 2025 DR 0104 Book's filing instructions and the Individual Income Tax Guide revised January 2026), so it can't answer from the DOR's other topic sheets, and it never reads tax amounts off the Colorado tax table. The gold set has no Colorado questions yet, so Colorado answer quality hasn't been measured.
- **TY2026 and TY2027 chat is thin.** Until the IRS posts the 2026 publications (Dec 2026 – Jan 2027), those years only have their Rev. Proc., and chat shows a banner. Adding them takes a manifest change and an ingestion run (BUILD_PLAN §12 item 4a), not code.
- **Calculator scope.** One W-2, standard deduction only, no credits, no other income, no 2025–2028 tip and overtime deductions. TY2026 and TY2027 results are estimates because those Tax Tables aren't published.
- **Explain my form** covers TY2025 only, and only the boxes on the sample forms (W-2 box 12 with code DD only). Uploads need a PDF with a text layer: scans and photos aren't read (no OCR), and fillable PDFs whose values live only in form fields may come back empty until they're printed to a new PDF.
- **Answer correctness** was 80% (judge-scored, one run of 52 questions). That's below the plain chatbot's 90% on in-scope questions, because TaxWise only says what its passages support. 6 of its 8 misses were partial answers. The trade-off is 100% valid citations and 100% out-of-scope refusals, against 8% for the chatbot.
- **No sign-in** on the API. Anyone with the deployed URL can spend the project's Anthropic and Voyage credit. A per-IP limit (60 Claude-backed requests an hour, DECISIONS #20) and an Anthropic spend limit cap the damage, and the Azure resources are deleted after the course.
- **Voice input** is English only. On a Mac it needs the on-device English model, which comes with Dictation (System Settings → Keyboard → Dictation); without it the mic shows "Speech recognition isn't available". On Windows, text appears a phrase at a time rather than word by word, and the Windows privacy setting "Let desktop apps access your microphone" must be on. The mic button is hidden on platforms without a recognizer.
- **The App isn't signed** for distribution, and its builds aren't part of CI.
- **Educational tool, not tax advice.** Every answer, explanation and calculator result says so.

## Build and test

```bash
dotnet build TaxWise.CI.slnf   # everything except the MAUI App
dotnet test TaxWise.CI.slnf
```

CI (`.github/workflows/ci.yml`) runs the same two commands on `ubuntu-latest`. The App isn't part of CI because the MAUI workload is too heavy.

# 1st presentation link
https://docs.google.com/presentation/d/1-NAtO33yZJG0BExMTAKbcu3BMdrtexmxr1D42kJGFK8/edit?slide=id.p#slide=id.p

# AI usage documentation
How we use AI is documented in [docs/AI_USAGE.md](docs/AI_USAGE.md), with session-by-session detail in [docs/prompt-log.md](docs/prompt-log.md).

- **Automatic logging:** `.claude/settings.json` hooks record every Claude Code session in this repo to `docs/ai-log/raw/<git-user>/`. You need `jq` (`brew install jq`; on Windows, `winget install jqlang.jq` plus Git Bash). Commit the raw logs along with your work.
- **Updating the report:** run `/ai-report` in Claude Code after each phase or PR. It drafts prompt-log entries and asks you multiple-choice questions for anything only you know.
- **Earlier sessions:** import them with `.claude/hooks/ai-log.sh backfill ~/.claude/projects/<this-project>/<session-id>.jsonl`.
- **Other AI tools** (ChatGPT, Copilot, …) aren't captured automatically. Mention them when `/ai-report` asks.
