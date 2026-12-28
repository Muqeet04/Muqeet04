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

**[Autumn #93](https://github.com/useautumn/typescript/pull/93) · Open**

Proposed a Convex adapter change that reduced the unminified browser ESM bundle from about 920 KB to 146 KB (**84% smaller in a local benchmark**). All 333 mocked compatibility cases matched the published adapter.

**[ZenML #5595](https://github.com/zenml-io/zenml/pull/5595) · Open**

Proposed a fix for loading sets containing nested tuples. Added regression coverage, ran 53 materializer tests successfully, and verified that previously saved artifacts loaded correctly with the fix.

<details>
<summary>More upstream pull requests (19)</summary>

| Project | Contribution |
| :--- | :--- |
| [ZenML #5599](https://github.com/zenml-io/zenml/pull/5599) | Preserve exported YOLO weights before temporary-directory cleanup. |
| [ZenML #5600](https://github.com/zenml-io/zenml/pull/5600) | Report the exact artifact version used for warm inference. |
| [ZenML #5602](https://github.com/zenml-io/zenml/pull/5602) | Separate YOLO training and validation images; verified zero overlap in a 50-image export experiment. |
| [ZenML #5603](https://github.com/zenml-io/zenml/pull/5603) | Correct mean average precision reporting at the requested overlap thresholds in the FiftyOne example. |
| [Evidence #3405](https://github.com/evidence-dev/evidence/pull/3405) | Correct 100% stacked charts with custom tooltip fields; verified original amounts and counts in Chromium. |
| [TwelveLabs #189](https://github.com/twelvelabs-io/twelvelabs-python/pull/189) | Correct sync/async Python SDK task polling examples and clarify search ranking. |
| [RAGFlow #24084](https://github.com/infiniflow/ragflow/pull/24084) | Preserve Markdown code blocks in Go TokenChunker while retaining separate record-delimiter and token-capped splitting modes. |
| [Omnara #1080](https://github.com/omnara-ai/omnara/pull/1080) · Draft | Fix event streaming for SDK clients configured for raw data. |
| [Hessian’s oapi-codegen fork #1](https://github.com/hessianhq/oapi-codegen/pull/1) | Restore server-sent event flushing for parameterized or mixed-case media types. |
| [Terminal CLI #21](https://github.com/terminal-api/terminal-cli/pull/21) | Reject missing values for non-boolean API options before making a request. |
| [Daft #7779](https://github.com/Eventual-Inc/Daft/pull/7779) | Preserve grayscale image dimensions before Pillow conversion in the image classification path. |
| [Cherry Studio #29910](https://github.com/CherryHQ/cherry-studio/pull/29910) · Open, reviewer-approved | Prevent a pending custom color save from overwriting an avatar preset selection; human review confirmed the fix and regression coverage. |
| [Omnara #1092](https://github.com/omnara-ai/omnara/pull/1092) · Draft | Preserve JSON response handling for custom-tool lookup, recovery and result submission when the SDK defaults to text. |
| [VESSL #14](https://github.com/vessl-ai/vessl-cloud-cookbook/pull/14) | Correct GPU benchmark timing, token counts, prompt validation and A100 cost normalization; verified with deterministic offline tests. |
| [SearchMIRA #1](https://github.com/SearchMIRA/Email_Assets/pull/1) | Make GIF size checks consistent for uppercase and mixed-case file extensions. |
| [Upstage MCP #25](https://github.com/UpstageAI/mcp-upstage/pull/25) | Preserve document outputs, handle inline schemas and keep startup messages out of JSON-RPC stdout; tested with synthetic inputs. |
| [PyMilvus #4058](https://github.com/milvus-io/pymilvus/pull/4058) | Support unfiltered async alias listing while retaining validation for collection names and timeouts. |
| [Webiny #6500](https://github.com/webiny/webiny-js/pull/6500) | Exclude retired Claude models from the catalog and fallback lists without silently switching existing presets. |
| [FastGPT #9247](https://github.com/labring/FastGPT/pull/9247) · Closed (unmerged) | Localize nested workflow errors without changing stored translation keys. |

</details>

These are upstream submissions; links show their current review and merge status.

## 03 / Additional research

**[Skin Lesion Classification](https://github.com/Muqeet04/skin-lesion-classification-ham10000)** — EfficientNetB3 prototype for seven HAM10000 classes, with Grad-CAM visualizations. The project reports 82.8% accuracy on a lesion-level held-out test set. Research prototype, not a clinical tool.

**[Crossing Lab](https://github.com/Muqeet04/crossing-lab)** — Vehicle-counting audit using public research footage and cached detections. In one clip, 23 predicted and 23 annotated crossings concealed one missed and one extra event. The [ServiceWatch Footfall replay](https://github.com/Muqeet04/servicewatch-footfall) explores a related counting problem on synthetic tracks. Both are independent experiments, not field deployments.

## 04 / Technical skills

| Area | Tools and concepts |
| :--- | :--- |
| Application development | React, TypeScript, Node.js, Express, REST APIs, MySQL, Socket.IO |
| AI and data | Python, TensorFlow, Keras, OpenCV, Streamlit, model evaluation |
| Mobile and deployment | Flutter, Dart, Android, Git, GitHub Actions, Vercel |
| Systems and research | C++, data structures, TCP/UDP, network simulation, Qiskit |
