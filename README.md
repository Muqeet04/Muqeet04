![Muqeet Mahmood’s Workbench: full-stack development and applied AI](./assets/workbench.svg)

I’m **Muqeet Mahmood**, a Computer Science student at **FAST-NUCES**, focused on full-stack development, applied AI and quantum computing. I build software for specific workflows, contribute fixes to open-source projects, and document the evidence behind my engineering decisions.

[Portfolio site](https://portfolio-two-alpha-58.vercel.app) · [LinkedIn](https://www.linkedin.com/in/muqeet-mahmood-30a62b334/) · [All repositories](https://github.com/Muqeet04?tab=repositories)

## 01 / Open-source engineering

Selected upstream pull requests, with reproducible changes and regression tests. These are **submitted for review**, not claimed as merged contributions.

| Project | Contribution |
| :--- | :--- |
| [ZenML](https://github.com/zenml-io/zenml) | Restored nested tuples in set artifacts ([#5595](https://github.com/zenml-io/zenml/pull/5595)); fixed temporary YOLO weight export lifetime ([#5599](https://github.com/zenml-io/zenml/pull/5599)); made warm inference report the version actually loaded ([#5600](https://github.com/zenml-io/zenml/pull/5600)). |
| [Autumn](https://github.com/useautumn/typescript/pull/93) | Reduced the Convex adapter's unminified browser ESM bundle by **84% in a local benchmark** (about 920 KB to 146 KB), preserving the existing API. |
| [Evidence](https://github.com/evidence-dev/evidence/pull/3405) | Fixed incorrect 100% stacked chart normalization when custom tooltip fields are present; verified the original values and counts in Chromium. |
| [TwelveLabs](https://github.com/twelvelabs-io/twelvelabs-python/pull/189) | Corrected sync/async Python SDK task polling examples and clarified search-result ranking behavior. |
| [RAGFlow](https://github.com/infiniflow/ragflow/pull/24084) | Preserved Markdown code blocks during custom-delimiter splitting in the Go ingestion pipeline. |
| [Omnara](https://github.com/omnara-ai/omnara/pull/1080) | Fixed SDK event streaming for clients configured to return raw data, with a regression test. |
| [FastGPT](https://github.com/labring/FastGPT/pull/9247) | Localized nested workflow errors using the request language while preserving the original stored error keys. |

## 02 / Industry

### [MM Spinning Calculator](https://github.com/Muqeet04/spinning-calculator)
**The problem:** Mill planners need to move between yarn counts, machine output, waste, and costing.  
**What I built:** An offline Flutter toolkit that brings those calculations into one workflow, with PDF reports. One codebase ships to the web and Android.

[Open the web app](https://spinning-calculator.vercel.app) · [Get the Android APK](https://github.com/Muqeet04/spinning-calculator/releases)  
`Flutter` `Dart` `GitHub Actions`

## 03 / Research and applied AI

### [LitReview Automator](https://github.com/Muqeet04/research-tool)
**The problem:** A summary is hard to trust if you can’t find the original passage.  
**What I built:** A tool that takes a reference list and an Excel template, finds legally accessible papers, and fills the workbook with extracted values backed by quotes and page references.

### [Invoice Confidence Validator](https://github.com/Muqeet04/invoice-confidence-validator)
**The experiment:** Investigated confidence versus correctness in 37 extraction runs across 11 synthetic invoice identities. One wrong date was returned at **96% extraction confidence**. Built a local Streamlit dashboard to inspect source evidence, compare review thresholds and validate extracted JSON with explicit rules. The findings are specific to the test data, not a production accuracy claim.

`Python` `Streamlit` `Document AI` `Data validation`

### [Skin Lesion Classification](https://github.com/Muqeet04/skin-lesion-classification-ham10000)
**The experiment:** An EfficientNetB3 prototype for seven HAM10000 lesion classes. The project reports **82.8% accuracy on a lesion-level held-out test set** and includes Grad-CAM visualizations to inspect model predictions. This is a research prototype, not a clinical tool.

`Python` `PyMuPDF` `Ollama` `TensorFlow` `Keras`

## 04 / Networks

### [TCP Congestion Control Explorer](https://github.com/Muqeet04/tcp-congestion-control-explorer)
**What happens when packets start dropping?** Change the network conditions and compare how TCP Reno, CUBIC, and BBR respond. The browser runs a packet-level simulation and charts congestion windows, throughput, RTT, and loss as it goes.

[Try the live simulator](https://tcp-congestion-control-explorer.vercel.app)  
`React` `TypeScript` `Vite` `D3`

## 05 / Collaboration

### [TaskFlow](https://github.com/Muqeet04/task-management-system)
A full-stack task manager with task sharing, progress tracking, and real-time notifications.

`React` `Node.js` `Express` `MySQL` `Socket.IO`

## 06 / Learning Lab

### [Quantum Computing Projects](https://github.com/Muqeet04/quantum-computing-projects)
**Can a quantum coin land the same way every time?** I used Qiskit to compare a single Hadamard gate, which gives roughly 50/50 outcomes, with two in a row, which always return the starting qubit to `0` in the ideal simulator. The same project uses histograms to show how measurements line up in a Bell pair and a three-qubit GHZ state.

`Python` `Qiskit` `Quantum circuit simulation`

## 07 / Technical skills

| Area | Tools and concepts |
| :--- | :--- |
| Application development | React, TypeScript, Node.js, Express, REST APIs, MySQL, Socket.IO |
| AI and data | Python, TensorFlow, Keras, OpenCV, Streamlit, model evaluation |
| Mobile and deployment | Flutter, Dart, Android, Git, GitHub Actions, Vercel |
| Systems and research | C++, data structures, TCP/UDP, network simulation, Qiskit |
