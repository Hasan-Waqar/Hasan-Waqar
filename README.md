<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F2027%2C50%3A203A43%2C100%3A2C5364&amp;height=220&amp;section=header&amp;text=Muhammad%20Hasan%20Waqar&amp;fontSize=44&amp;fontColor=ffffff&amp;fontAlignY=36&amp;desc=AI%20Engineer%20%C2%B7%20RAG%20%C2%B7%20LLMs%20%C2%B7%20Computer%20Vision%20%C2%B7%20On-device%20ML%20%C2%B7%20MLOps&amp;descSize=17&amp;descAlignY=58&amp;animation=fadeIn"/>
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A83A4D4%2C100%3AB6FBFF&amp;height=220&amp;section=header&amp;text=Muhammad%20Hasan%20Waqar&amp;fontSize=44&amp;fontColor=0F2027&amp;fontAlignY=36&amp;desc=AI%20Engineer%20%C2%B7%20RAG%20%C2%B7%20LLMs%20%C2%B7%20Computer%20Vision%20%C2%B7%20On-device%20ML%20%C2%B7%20MLOps&amp;descSize=17&amp;descAlignY=58&amp;animation=fadeIn" alt="Muhammad Hasan Waqar · AI Engineer"/>
</picture>

<p align="center">
  <a href="https://hasan-waqar.github.io"><img src="https://img.shields.io/badge/Portfolio-0EA5E9?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Portfolio "/></a>
  <a href="https://www.linkedin.com/in/hasan-waqar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn "/></a>
  <a href="mailto:hasanwaqar13.9.3@gmail.com"><img src="https://img.shields.io/badge/hasanwaqar13.9.3%40gmail.com-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="hasanwaqar13.9.3@gmail.com"/></a>
</p>

I'm a Computer Science graduate from **FAST-NUCES** (3.51 CGPA, 2× Dean's List) who builds AI systems end to end:
from custom models running offline on a budget phone to LLM pipelines and production MLOps.

- 📱 **On-device ML:** offline document-OCR app with custom CRNNs for digits and Urdu/Sindhi names: **~88%** on real photos, **92.5%** on unseen layouts, runs on a 32-bit phone
- 🏥 **Multimodal AI:** ICU monitoring that fuses vision, audio and an LLM verifier: **97.2% accuracy, 1.8% false alarms, 1.31 s alerts**
- 🧠 **GenAI & NLP:** multimodal RAG with 4-bit Mistral-7B on a single T4 · BERT semantic search (**NDCG@5 0.940**) · English→Urdu mBART (**BLEU 57.2**)
- 🏭 **MLOps:** drift detection and auto-retraining, FastAPI on AWS EC2, Docker, Prometheus + Grafana + Slack alerts, GitHub Actions CI/CD
- ⚡ **Low-level:** CUDA C++ neural network rewritten down to cuBLAS on tensor cores: training **48 s → 0.19 s (~255× faster)**
- 💻 **Full-stack:** production MERN and Laravel apps shipped during industry internships

## Featured projects

### 📄 [Offline ID-Document Reader](https://github.com/Hasan-Waqar/bform-reader)
Turns a phone photo of a child-registration document into checked, structured data, fully on-device, with custom CRNN models for digits and Urdu/Sindhi names.

<img src="https://img.shields.io/badge/IDs%20%26%20dates-~88%25-2ea44f?style=flat-square" alt="IDs & dates ~88%"/> <img src="https://img.shields.io/badge/unseen%20layouts-92.5%25-1f6feb?style=flat-square" alt="unseen layouts 92.5%"/> &nbsp;<sub>Kotlin · PyTorch · ONNX · OpenCV</sub>

<img src="https://raw.githubusercontent.com/Hasan-Waqar/bform-reader/main/docs/screenshots.png" width="100%" alt="B-Form Reader app: scan, review each field, export (synthetic document)"/>

### 🏥 [Vital Guardian](https://github.com/Hasan-Waqar/vital-guardian)
Multimodal ICU monitoring: vision and audio models detect falls, seizures and distress locally, and Gemini verifies each alert before it reaches a nurse.

<img src="https://img.shields.io/badge/accuracy-97.2%25-2ea44f?style=flat-square" alt="accuracy 97.2%"/> <img src="https://img.shields.io/badge/false%20alarms-1.8%25-1f6feb?style=flat-square" alt="false alarms 1.8%"/> &nbsp;<sub>OpenVINO · MoViNet · Whisper · FastAPI</sub>

### 📊 [Multimodal RAG](https://github.com/Hasan-Waqar/multimodal-rag)
Question answering over PDFs full of tables and charts: pages read as images, CLIP + MPNet retrieval in ChromaDB, cross-encoder reranking, 4-bit Mistral-7B.

<img src="https://img.shields.io/badge/LLM-Mistral--7B%204--bit-2ea44f?style=flat-square" alt="LLM Mistral-7B 4-bit"/> <img src="https://img.shields.io/badge/GPU-single%20T4-1f6feb?style=flat-square" alt="GPU single T4"/> &nbsp;<sub>PyTorch · Hugging Face · ChromaDB</sub>

<p align="center">
  <img src="https://raw.githubusercontent.com/Hasan-Waqar/multimodal-rag/main/images/demo_text_query.png" width="49%" alt="RAG answering with a reconstructed financial table"/>
  <img src="https://raw.githubusercontent.com/Hasan-Waqar/multimodal-rag/main/images/demo_image_search.png" width="49%" alt="Searching the documents by chart image"/>
</p>

### ⚙️ [End-to-End MLOps Pipeline](https://github.com/Hasan-Waqar/mlops-pipeline)
Drift detection and auto-retraining, a FastAPI model service on AWS EC2, Prometheus + Grafana monitoring with Slack alerts, and CI/CD from lint to deploy.

<img src="https://img.shields.io/badge/tests-19%20passing-2ea44f?style=flat-square" alt="tests 19 passing"/> <img src="https://img.shields.io/badge/alerts-7%20rules-1f6feb?style=flat-square" alt="alerts 7 rules"/> &nbsp;<sub>Docker · AWS · Prometheus · GitHub Actions</sub>

### 🔎 [Semantic Product Search](https://github.com/Hasan-Waqar/semantic-product-search)
A BERT cross-encoder fine-tuned on Amazon's ESCI shopping queries to rank products by meaning instead of keywords.

<img src="https://img.shields.io/badge/NDCG%405-0.940-2ea44f?style=flat-square" alt="NDCG@5 0.940"/> <img src="https://img.shields.io/badge/MAP-0.966-1f6feb?style=flat-square" alt="MAP 0.966"/> &nbsp;<sub>PyTorch · Transformers</sub>

<img src="https://raw.githubusercontent.com/Hasan-Waqar/semantic-product-search/main/images/demo_search.png" width="100%" alt="Semantic search ranking products for flower decoration"/>

### ⚡ [CUDA Neural Network](https://github.com/Hasan-Waqar/cuda-mnist-neural-net)
One network written four times, from plain C to cuBLAS on tensor cores, with every optimisation benchmarked.

<img src="https://img.shields.io/badge/speed--up-~255x-2ea44f?style=flat-square" alt="speed-up ~255x"/> <img src="https://img.shields.io/badge/training-0.19%20s-1f6feb?style=flat-square" alt="training 0.19 s"/> &nbsp;<sub>CUDA · cuBLAS · C</sub>

## More projects

- ♻️ **[Waste Detection & Segmentation](https://github.com/Hasan-Waqar/taco-waste-detection):** YOLOv8 + attention Res-U-Net on TACO, +45% recall
- 🗣️ **[English → Urdu Translation](https://github.com/Hasan-Waqar/english-urdu-translation):** fine-tuned mBART-50, BLEU 57.2
- 🔐 **[Secure Chat](https://github.com/Hasan-Waqar/secure-chat-e2e):** end-to-end encrypted chat with its own CA and forward secrecy
- 🏢 **[HR Management System](https://github.com/Hasan-Waqar/hr-management-system):** Django + PostgreSQL, leave approvals and a dashboard per role (team of 3)
- 💸 **[Budget Tracker](https://github.com/Hasan-Waqar/budget-tracker-app):** full-stack MERN app with JWT cookie auth and admin roles ([live](https://budget-tracker-app-pi-lovat.vercel.app))
- 🕸️ **[Parallel Dynamic Shortest Paths](https://github.com/Hasan-Waqar/dynamic-sssp-parallel):** incremental SSSP with OpenMP and MPI + METIS
- 🏎️ **[TORCS AI Driver](https://github.com/Hasan-Waqar/torcs-ai-driver):** neural networks that learn to race from human laps

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,opencv,sklearn,fastapi,flask,docker,kubernetes,aws,githubactions,prometheus,grafana&amp;theme=dark&amp;perline=13" alt="AI and MLOps"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=react,ts,nodejs,express,kotlin,postgres,mongodb,mysql,cpp,java,linux,git&amp;theme=dark&amp;perline=12" alt="Apps, data and languages"/>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F2027%2C50%3A203A43%2C100%3A2C5364&amp;height=120&amp;section=footer" alt=""/>
