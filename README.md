# MD Jubayer Hossain

**AI and data engineering student at Woosong University (Department of AI & Big Data), Daejeon, Korea.**
I build machine learning systems across LLMs and agents, computer vision, classical ML and cloud
deployment, and I measure them: accuracy on held-out data, latency, and tests in CI.

**Looking for:** an AI / ML / data engineering internship in Korea.
<!-- Optional: add your availability, e.g. "Available from March 2027, full time". -->

---

## What I work on

| Area | Projects |
|---|---|
| **LLM systems and agents** | TransformX (self-hosted LLM translation), JARVIS (multi-agent assistant), Doc-Chat (RAG from scratch) |
| **Computer vision** | Hand Gesture Controller (real-time, CPU only), Invoice AI (OCR) |
| **Machine learning and data** | Heart disease classifier (cost-aware thresholds) <!-- add the data pipeline project here --> |
| **Cloud and MLOps** | Docker, GitHub Actions, VPS deployment with systemd, Azure App Service <!-- add the deployed ML service here --> |

## Featured projects

| Project | What it does | Measured result | Stack |
|---|---|---|---|
| [**TransformX**](https://github.com/JubayerRafin/Document-Transformation) | Translates PDF, Word and PowerPoint into 11 languages and redacts personal data while keeping the original layout. Self-hosted on one GPU server. | TranslateGemma 12B: MetricX-24 2.09, COMET-22 0.920 on 1,997 held-out paragraphs (20 language pairs). 50-page manual into Korean at 6.3 s/page on an L40S. | vLLM · PaddleOCR · BabelDOC · FastAPI · Next.js · Docker · GitHub Actions |
| [**JARVIS**](https://github.com/JubayerRafin/jarvis) | Personal multi-agent assistant on Telegram and a web dashboard: model routing, a hard monthly budget cap and an approval gate for risky actions. Runs on a VPS. | 290+ tests in CI with mocked APIs; systemd watchdog, health checks and nightly verified backups. | Python asyncio · LLM APIs · SQLite FTS5 · systemd · GitHub Actions |
| [**Hand Gesture Controller**](https://github.com/JubayerRafin/Real-Time-Hand-Gesture-Controller) | Controls the mouse, scrolling, volume and media with hand gestures from an ordinary webcam, CPU only. | 86.8% accuracy, macro F1 0.909 on 258 held-out photos. About 10.5 ms per frame on one CPU core. | MediaPipe · OpenCV · PyAutoGUI · pytest |
| [**Deep Doc Extractor**](https://github.com/JubayerRafin/Deep-Doc-Extractor) | Offline pipeline that turns PDF technical manuals into LLM-ready Q&A datasets and a cited RAG chatbot. Capstone with industry partner HP Printing Korea; I was team lead and pipeline architect. | 1,739 Q&A pairs at 89.1% NLI faithfulness, 0.58% near-duplicates. Table F1 0.94, image F1 0.90 on a 241-page manual. | pdfplumber · Camelot · Ollama · ChromaDB · DeBERTa NLI · Streamlit |

<!-- Coming next: a data pipeline on Korean public data, and a deployed ML service with Docker, CI/CD and monitoring. Add a row for each here when they are public. -->

## More projects

- [**Invoice AI**](https://github.com/JubayerRafin/invoice-ai): OCR receipt and invoice extraction with batch triage and a review screen; total amount 100% on a 19-receipt labeled set. [Live demo](https://invoice-ai-ruwz3i3jqdta9avuvhfnt2.streamlit.app)
- [**Doc-Chat**](https://github.com/JubayerRafin/doc-chat): RAG built from scratch with cited answers and refusal when the answer is missing. [Live demo](https://doc-chat-2o9ghd3ukpb6sqjjshidx4.streamlit.app)
- [**Heart disease classifier**](https://github.com/JubayerRafin/heart-disease-ml): KNN, logistic regression and random forest; a cost-aware threshold cut missed cases from 5 to 2.
- [**To-do app on Azure**](https://github.com/JubayerRafin/project5-todo-app): Flask app on Azure App Service with Azure SQL (team course project).

---

## Skills

- **Machine learning and LLMs:** scikit-learn, Hugging Face transformers, sentence-transformers, vLLM and Ollama serving, RAG, multi-agent systems, LLM evaluation (NLI faithfulness, MetricX, COMET)
- **Computer vision:** OpenCV, MediaPipe, PaddleOCR
- **Data and back end:** Python, pandas, SQL (SQLite, SQLAlchemy), FastAPI, Flask, Streamlit
- **Infrastructure:** Docker, GitHub Actions, Linux and systemd, GPU servers (RunPod), Azure App Service
<!-- Add or remove items so this list matches what you are comfortable being interviewed on. -->

## How I work

- I measure before I decide: each featured project reports its accuracy or speed on held-out data, and the numbers are reproducible from the repo.
- I write tests that run without a GPU or API key, so CI can check every change.
- I document design choices and limitations, including the experiments that did not work.

---

## Education

- **Woosong University**, Daejeon, Korea: Department of AI & Big Data <!-- add degree and expected graduation, e.g. "B.S., expected 2027" -->

<!-- Fill these in, then remove the comment markers so they show:

## Languages

For example: English (fluent), Bengali (native), Korean (TOPIK level _)

## Contact

- Email: your.email@example.com
- LinkedIn: https://www.linkedin.com/in/your-profile
- Portfolio or CV: link
-->
