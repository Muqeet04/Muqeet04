![Muqeet Mahmood’s Workbench: full-stack development and applied AI](./assets/workbench.svg)

I’m **Muqeet Mahmood**, a Computer Science student at **FAST-NUCES**. I build web and mobile tools, run experiments on AI reliability, contribute fixes to open-source projects, and explore quantum computing.

[Portfolio site](https://portfolio-two-alpha-58.vercel.app) · [LinkedIn](https://www.linkedin.com/in/muqeet-mahmood-30a62b334/) · [All repositories](https://github.com/Muqeet04?tab=repositories)

## 01 / Selected projects

### [Spin Logic](https://github.com/Muqeet04/spinning-calculator) · Industry
An offline Flutter toolkit for cotton-spinning mills that brings yarn count conversion, production planning, waste and costing into one workflow with PDF export. Available for web and Android.

[Try the web app](https://spinning-calculator.vercel.app) · [Android releases](https://github.com/Muqeet04/spinning-calculator/releases)  
`Flutter` `Dart` `GitHub Actions`

### [TCP Congestion Control Explorer](https://github.com/Muqeet04/tcp-congestion-control-explorer) · Networks
Compare Reno, CUBIC and BBR under the same simulated network conditions. A browser-based TypeScript packet simulator charts congestion window, throughput, RTT and packet loss.

[Try the simulator](https://tcp-congestion-control-explorer.vercel.app)  
`React` `TypeScript` `D3`

### [Invoice Confidence Validator](https://github.com/Muqeet04/invoice-confidence-validator) · Applied AI
In 37 runs across 11 synthetic invoice identities, one incorrect date came back with **96% extraction confidence**. I built a Streamlit dashboard to inspect source PDFs and compare confidence thresholds with explicit validation rules. These are experimental findings, not production accuracy estimates.

[Walkthrough and findings](https://github.com/Muqeet04/invoice-confidence-validator#a-two-minute-walkthrough)  
`Python` `Streamlit` `Document AI`

### [LitReview Automator](https://github.com/Muqeet04/research-tool) · Research
Give it a reference list and an Excel template. It finds legally accessible papers and fills the workbook with extracted fields, source quotes and page references to support verification.

`Python` `PyMuPDF` `Ollama`

### [TaskFlow](https://github.com/Muqeet04/task-management-system) · Full-stack
A full-stack task manager with task sharing, progress tracking and real-time notifications.

`React` `Node.js` `Express` `MySQL` `Socket.IO`

### [Quantum Computing Projects](https://github.com/Muqeet04/quantum-computing-projects) · Learning Lab
Hands-on Qiskit experiments comparing superposition, interference, Bell pairs and GHZ states on an ideal simulator. A single Hadamard gate gives roughly 50/50 outcomes; two in succession return the starting qubit to zero.

`Python` `Qiskit` `Circuit simulation`

## 02 / Open-source engineering

**Merged upstream (9 of 85 submitted pull requests across 78 repositories)**

- **[Omnara #1080](https://github.com/omnara-ai/omnara/pull/1080)** — Preserve SDK event streaming for clients configured for raw data. The maintainer accepted the fix and its dedicated regression test.
- **[Omnara #1092](https://github.com/omnara-ai/omnara/pull/1092)** — Preserve JSON handling for custom-tool worker operations. Regression coverage checks lookup, recovery and result validation; 303 SDK tests passed in an isolated local run.
- **[SumitUp AI #17](https://github.com/SumitUp-AI/sumitup-ai-meet/pull/17)** — Limit meeting-chat retrieval to the latest four messages plus a saved summary, retaining older messages if summarization fails.
- **[Redmine Mentions #81](https://github.com/arkhitech/redmine_mentions/pull/81)** — Correct exact project-user mention matching; five standalone Ruby regression tests checked notification selection.
- **[Omnara #1109](https://github.com/omnara-ai/omnara/pull/1109)** — Preserve complete Unicode code points in tool previews when truncating labels; all 12 focused tool-label tests passed.
- **[Dreamshift #8885](https://github.com/dreamshiftdev/dreamshift/pull/8885)** — Correct the Inbox calendar heading across New Year by comparing years in the display time zone. Codex-assisted verification included 2,205 web tests and a local Chromium reproduction.
- **[RAGFlow #24084](https://github.com/infiniflow/ragflow/pull/24084)** — Preserve Markdown code blocks in Go TokenChunker without changing prose delimiter behavior or the existing oversized-block token cap; parser-to-chunker regression coverage; included in the [December 30 nightly source](https://github.com/infiniflow/ragflow/blob/7f054ec/internal/ingestion/component/chunker/token_enhanced_test.go).
- **[IPGeolocation MCP #178](https://github.com/IPGeolocation/ipgeolocation-io-mcp/pull/178)** — Validate coordinate strings consistently before requests. A maintainer confirmed the regression tests caught the problem and passed after the fix.

- **[Ksoup #131](https://github.com/fleeksoft/ksoup/pull/131)** — Correct relative URL resolution when colons appear in paths, queries or fragments; merged into the development branch with regression coverage.

All three Omnara fixes are credited in the [cluster v0.2.44 release](https://github.com/omnara-ai/omnara/releases/tag/cluster-v0.2.44).

**[Autumn #93](https://github.com/useautumn/typescript/pull/93) · Open**

Proposed a Convex adapter change that reduced the unminified browser ESM bundle from about 920 KB to 146 KB (**84% smaller in a local benchmark**). All 333 mocked compatibility cases matched the published adapter.

**[ZenML #5595](https://github.com/zenml-io/zenml/pull/5595) · Open**

Proposed a fix for loading sets containing nested tuples. Added regression coverage, ran 53 materializer tests successfully, and verified that previously saved artifacts loaded correctly with the fix. A reviewer independently confirmed nested tuples load again; the PR remains open.

<details>
<summary>More upstream pull requests (74)</summary>

| Project | Contribution |
| :--- | :--- |
| [ZenML #5599](https://github.com/zenml-io/zenml/pull/5599) | Preserve exported YOLO weights before temporary-directory cleanup. |
| [ZenML #5600](https://github.com/zenml-io/zenml/pull/5600) | Report the exact artifact version used for warm inference. |
| [ZenML #5602](https://github.com/zenml-io/zenml/pull/5602) | Separate YOLO training and validation images; verified zero overlap in a 50-image export experiment. |
| [ZenML #5603](https://github.com/zenml-io/zenml/pull/5603) | Correct mean average precision reporting at the requested overlap thresholds in the FiftyOne example. |
| [Evidence #3405](https://github.com/evidence-dev/evidence/pull/3405) | Correct 100% stacked charts with custom tooltip fields; verified original amounts and counts in Chromium. |
| [TwelveLabs #189](https://github.com/twelvelabs-io/twelvelabs-python/pull/189) | Correct sync/async Python SDK task polling examples and clarify search ranking. |
| [Hessian’s oapi-codegen fork #1](https://github.com/hessianhq/oapi-codegen/pull/1) | Restore server-sent event flushing for parameterized or mixed-case media types. |
| [Terminal CLI #21](https://github.com/terminal-api/terminal-cli/pull/21) | Reject missing values for non-boolean API options before making a request. |
| [Daft #7779](https://github.com/Eventual-Inc/Daft/pull/7779) | Preserve grayscale image dimensions before Pillow conversion in the image classification path. |
| [Cherry Studio #29910](https://github.com/CherryHQ/cherry-studio/pull/29910) · Open, reviewer-approved | Prevent a pending custom color save from overwriting an avatar preset selection; human review confirmed the fix and regression coverage. |
| [VESSL #14](https://github.com/vessl-ai/vessl-cloud-cookbook/pull/14) | Correct GPU benchmark timing, token counts, prompt validation and A100 cost normalization; verified with deterministic offline tests. |
| [SearchMIRA #1](https://github.com/SearchMIRA/Email_Assets/pull/1) | Make GIF size checks consistent for uppercase and mixed-case file extensions. |
| [Upstage MCP #25](https://github.com/UpstageAI/mcp-upstage/pull/25) | Preserve document outputs, handle inline schemas and keep startup messages out of JSON-RPC stdout; tested with synthetic inputs. |
| [PyMilvus #4058](https://github.com/milvus-io/pymilvus/pull/4058) | Support unfiltered async alias listing while retaining validation for collection names and timeouts. |
| [Webiny #6500](https://github.com/webiny/webiny-js/pull/6500) · Closed (unmerged) | Reported retired models remaining selectable; the maintainer acknowledged the issue and plans to update the centralized catalog. |
| [Rivet #6127](https://github.com/rivet-dev/rivet/pull/6127) | Propose setup and startup corrections for nine workspace examples; project feedback confirmed two issues and indicated they will be handled internally. |
| [Convoy #2936](https://github.com/frain-dev/convoy/pull/2936) | Support PostgreSQL and Redis Unix-socket configuration; checked locally with TCP disabled. |
| [MemOS #2839](https://github.com/MemTensor/MemOS/pull/2839) | Preserve source conversation text for serialized memory candidates in the reranker. |
| [Notesnook Importer #371](https://github.com/streetwriters/notesnook-importer/pull/371) | Preserve scheduled Evernote reminders during ENEX import. |
| [Unlayer React Email Editor #550](https://github.com/unlayer/react-email-editor/pull/550) | Compare complete resolved embed URLs to avoid redundant or incorrectly skipped script loading. |
| [GleamHRM #144](https://github.com/glowlogix/gleamhrm/pull/144) | Align monthly absence counts with employee joining dates. |
| [Cam Feed AI Classifier #1](https://github.com/datumbrain/cam-feed-ai-classifier/pull/1) | Reset pose confidence for people away from desks; verified with synthetic detections. |
| [Sagawise #43](https://github.com/venturenox/sagawise/pull/43) | Validate publish payloads locally in the Python SDK. |
| [RipeSeed #150](https://github.com/RipeSeed/ask-ripeseed/pull/150) | Preserve Unicode graphemes when truncating chat titles. |
| [Prixite Zulip MCP #2](https://github.com/prixite/zulip-mcp/pull/2) | Avoid an unnecessary wait when the rate-limit retry budget is exhausted. |
| [Tensor Labs #1](https://github.com/tensorlabs-io/llm-evaluation/pull/1) | Correct ROUGE-1 recall for repeated reference tokens. |
| [OpenSourceBilling #137](https://github.com/vteams/open-source-billing/pull/137) | Group weekly project tasks by ISO week-year to keep New Year dates in the correct week. |
| [Backend.AI #18358](https://github.com/lablup/backend.ai/pull/18358) | Preserve model-service startup error reporting through cleanup and lifecycle handling. |
| [Graphify #6408](https://github.com/Graphify-Labs/graphify/pull/6408) | Add a dependency-ordered onboarding walkthrough to wiki export; includes focused tests and deterministic local graph output. |
| [Voice Studio #46](https://github.com/msrbuilds/voice-studio/pull/46) | Preserve literal transcript text in WebVTT exports; validated synthetic cues with a parser. |
| [MiniMax MCP #114](https://github.com/MiniMax-AI/MiniMax-MCP/pull/114) | Preserve the MIME type of local video first frames; verified with mocked requests. |
| [CommandCode Desktop #229](https://github.com/CommandCodeAI/desktop/pull/229) | Report the exact pinned release when an installer package is missing. |
| [DigitalOcean PyDO #928](https://github.com/digitalocean/pydo/pull/928) | Support bare carriage returns in synchronous and asynchronous server-sent event streams. |
| [ClassifAI #1340](https://github.com/10up/classifai/pull/1340) | Return empty content when the available token budget is exhausted. |
| [Nebula Python #437](https://github.com/vesoft-inc/nebula-python/pull/437) | Stop result printing after an error or empty result; tested with synthetic responses. |
| [Automattic Juice #750](https://github.com/Automattic/juice/pull/750) | Use decimal output for non-positive alphabetic CSS counters; PR reports 370 passing Node tests. |
| [Easy Digital Downloads #9863](https://github.com/awesomemotive/easy-digital-downloads/pull/9863) | Choose the higher-contrast black or white text for automatically styled buttons; verified with focused local WordPress tests. |
| [Rich Snippets #312](https://github.com/brainstormforce/all-in-one-schemaorg-rich-snippets/pull/312) · Closed (unmerged) | Proposed video duration validation; the maintainers credited and carried the approach forward in their merged [replacement #313](https://github.com/brainstormforce/all-in-one-schemaorg-rich-snippets/pull/313). |
| [SerpApi Python #63](https://github.com/serpapi/serpapi-python/pull/63) | Return raw text for non-object JSON in synchronous and asynchronous SDK responses; 221 selected offline tests passed. |
| [mlop #12](https://github.com/mlop-ai/mlop/pull/12) | Support Mask R-CNN and indirect PyTorch module subclasses in model tracking; checked with synthetic CPU inference and training. |
| [Frappe Manager #580](https://github.com/rtCamp/Frappe-Manager/pull/580) | Reject requested Python version ranges beginning at or above Frappe’s exclusive upper bound; 66 focused tests passed. |
| [WP Search with Algolia #599](https://github.com/WebDevStudios/wp-search-with-algolia/pull/599) | Keep UTF-8 characters intact when splitting indexed post content; checked 204 local helper cases. |
| [Remote JSON Schema Form #285](https://github.com/remoteoss/json-schema-form/pull/285) | Skip unnecessary grapheme segmentation when no length constraint is present, retaining pattern and format validation. |
| [BISHENG #3103](https://github.com/dataelement/bisheng/pull/3103) | Preserve literal trailing hashes in Markdown headings and inherited navigation paths; covered by local parser tests. |
| [Pulse AI Python #5](https://github.com/Pulse-Software-Corp/pulse-ai-python/pull/5) | Encode multipart JSON fields as UTF-8 bytes for older HTTPX releases; verified offline across dependency versions. |
| [Delivery Hero Helm Charts #880](https://github.com/deliveryhero/helm-charts/pull/880) | Migrate the MLflow autoscaler to autoscaling/v2; verified local Helm manifests and lint, not a live cluster. |
| [ElevenLabs Python #1004](https://github.com/elevenlabs/elevenlabs-python/pull/1004) | Interpret timezone-free HTTP Retry-After dates as UTC; 27 focused tests passed in each of three local time zones. |
| [Roboflow Supervision #3583](https://github.com/roboflow/supervision/pull/3583) | Add optional padding to preserve odd-sized video frames; 322 local video tests passed with OpenCV. |
| [Replit Python #267](https://github.com/replit/replit-py/pull/267) | Preserve observed-list mutation callbacks after in-place repetition; verified with offline regression tests. |
| [Cua #11601](https://github.com/trycua/cua/pull/11601) · Draft | Skip image-free rows in fullscreen trace navigation; 28 local trace-viewer tests passed. |
| [Cua #11602](https://github.com/trycua/cua/pull/11602) · Draft | Keep fullscreen timeline width in sync with screenshots; verified with synthetic traces in local Chromium. |
| [TDengine Driver Go #386](https://github.com/taosdata/driver-go/pull/386) | Correct millisecond and microsecond timestamp conversion across wide date ranges; 104 selected local tests passed. |
| [Nextcloud Recognize #1679](https://github.com/nextcloud/recognize/pull/1679) | Show recent file-processing errors in admin settings; synthetic local verification and four new tests passed, with the same 67 nonpassing tests as upstream. |
| [Greptime PromQL Parser #168](https://github.com/GreptimeTeam/promql-parser/pull/168) | Preserve label names when formatting OR selectors; local Rust tests, formatting and lint passed. |
| [Toptal Keycodes #373](https://github.com/toptal/keycodes/pull/373) | Show descriptions for uppercase letter keys; all 21 local utility tests passed. |
| [Deepgram Python Captions #28](https://github.com/deepgram/deepgram-python-captions/pull/28) | Preserve the original transcript during SRT and WebVTT export; all 50 local tests passed. |
| [Shopify Toxiproxy #859](https://github.com/Shopify/toxiproxy/pull/859) | Preserve Go client error wrapping for callers; local client tests and vet passed. |
| [AssemblyAI Python #442](https://github.com/AssemblyAI/assemblyai-python-sdk/pull/442) | Merge custom spelling rules before serialization to avoid redundant entries; 1,283 local unit tests passed. |
| [Supabase JS #3191](https://github.com/supabase/supabase-js/pull/3191) | Preserve Realtime broadcast mount paths when removing the transport suffix; 530 package tests passed locally, one skipped. |
| [Databend #21694](https://github.com/databendlabs/databend/pull/21694) | Handle missing and zero timings in benchmark reports; verified with synthetic reports, not a cloud benchmark. |
| [Yek #291](https://github.com/prooflinedev/yek/pull/291) | Make configuration tests portable and add informational Windows CI; 62 targeted Windows tests and 404 Linux tests passed, with five existing Windows failures unchanged. |
| [Firecrawl #6899](https://github.com/firecrawl/firecrawl/pull/6899) | Reject boolean wait-for values before integer coercion; 792 local Python SDK unit tests passed. |
| [Notion SDK #884](https://github.com/makenotion/notion-sdk-js/pull/884) | Preserve earlier session events when a later SSE frame lacks a name; 182 selected SDK tests passed. |
| [AutoRAG #2617](https://github.com/Marker-Inc-Korea/AutoRAG/pull/2617) | Preserve source values in JSON, vCard and calendar parsers; all 314 focused parser tests passed. |
| [cloud-init #7455](https://github.com/canonical/cloud-init/pull/7455) | Reject unrecognized network v2 device keys in the built-in validator; verified against synthetic configuration in an isolated Linux guest without Netplan. |
| [Mattermost GitHub Plugin #1122](https://github.com/mattermost/mattermost-plugin-github/pull/1122) | Preselect the channel’s configured default repository in the Create Issue dialog; 49 local webapp tests passed. |
| [Exa Python #324](https://github.com/exa-labs/exa-py/pull/324) | Honor Websets polling deadlines in sync and async helpers; 850 local tests passed, 32 skipped. |
| [Karapace #1449](https://github.com/Aiven-Open/karapace/pull/1449) | Honor requested JSON indentation and spacing; all 30 focused tests passed. |
| [Awesome SaaS #94](https://github.com/Alchemyst-ai/awesome-saas/pull/94) | Read all leaderboard search pages and preserve output on API errors; checked against synthetic responses. |
| [LanceDB #7758](https://github.com/lancedb/lancedb/pull/7758) | Use bounded range reads for BlobReader lines; a local loopback replay reduced 257 requests to one, with 23 focused tests passing. |
| [Ultralytics #28144](https://github.com/ultralytics/ultralytics/pull/28144) · Closed (unmerged) | Proposed UTF-8 BOM handling in CSV, TXT and stream source lists; the project team confirmed the cause, but [the maintainer declined a piecemeal restoration](https://github.com/ultralytics/ultralytics/pull/28144#issuecomment-8302019332). |
| [Braintrust Python SDK #1401](https://github.com/braintrustdata/braintrust-sdk-python/pull/1401) | Distinguish explicit null values from missing fields in eval row filters; 195 focused tests passed, 5 skipped. |
| [dateparser #1734](https://github.com/scrapinghub/dateparser/pull/1734) · Closed (unmerged) | Proposed preserving source positions for appended time spans; closed without merge. |
| [FastGPT #9247](https://github.com/labring/FastGPT/pull/9247) · Closed (unmerged) | Localize nested workflow errors without changing stored translation keys. |

</details>

These are upstream submissions, not all merged. As of January 2, 2027: 9 merged, 71 open (including 2 drafts), and 5 closed without merge. Links show their current review and merge status.

## 03 / Additional research

**[Skin Lesion Classification](https://github.com/Muqeet04/skin-lesion-classification-ham10000)** — EfficientNetB3 prototype for seven HAM10000 classes, with Grad-CAM visualizations. The project reports 82.8% accuracy on a lesion-level held-out test set. Research prototype, not a clinical tool.

**[Crossing Lab](https://github.com/Muqeet04/crossing-lab)** — Vehicle-counting audit using public research footage and cached detections. In one clip, 23 predicted and 23 annotated crossings concealed one missed and one extra event. The [ServiceWatch Footfall replay](https://github.com/Muqeet04/servicewatch-footfall) explores a related counting problem on synthetic tracks. Both are independent experiments, not field deployments.

**[Signal Check](https://github.com/Muqeet04/signal-check)** — Independent vehicle-zone alert study on annotated road-camera footage. Motion-based sampling retained every baseline-matched event across four validation clips while reducing detector calls from 400 to 340; interruption replays expose missed-event tradeoffs. [Follow-up results](https://github.com/Muqeet04/signal-check/blob/main/follow-up.md) are local experiments, not production performance.

**[Cut Check](https://github.com/Muqeet04/cut-check)** — Independent video-analysis study using public demo material and a synthetic timing benchmark. Tests examine edge contact, frame alignment and caption timing; the results describe local experiments, not defects proven in a production renderer.

## 04 / Technical skills

| Area | Tools and concepts |
| :--- | :--- |
| Application development | React, TypeScript, Node.js, Express, REST APIs, MySQL, Socket.IO |
| AI and data | Python, TensorFlow, Keras, OpenCV, Streamlit, model evaluation |
| Mobile and deployment | Flutter, Dart, Android, Git, GitHub Actions, Vercel |
| Systems and research | C++, data structures, TCP/UDP, network simulation, Qiskit |
