# Hi, I'm Hasan 👋

**AI engineer in Islamabad.** I build AI systems that actually run: RAG and LLM pipelines,
computer vision, on-device ML, and the MLOps around them. What I enjoy most is the part
after the notebook: messy real-world input, the hardware you actually have, and an app
people can use.

I've shipped production web apps (MERN, Laravel) in industry and built ML systems from
multimodal patient monitoring to an offline OCR app that runs on a budget Android phone.
BS Computer Science, FAST-NUCES (3.51 CGPA, 2× Dean's List).

**Looking for:** remote or overseas AI/ML engineering roles, and freelance work where AI
meets a real product.

🌐 [hasan-waqar.github.io](https://hasan-waqar.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/hasan-waqar) · 📧 hasanwaqar13.9.3@gmail.com

---

## Featured projects

### 📄 [Offline ID-Document Reader](https://github.com/Hasan-Waqar/bform-reader) · Android, on-device ML
Turns a phone photo of a child-registration document into checked, structured data, fully offline.
- Two custom CRNNs (CNN + BiLSTM + CTC) in PyTorch → ONNX: digits/dates and Urdu/Sindhi names
- OpenCV pipeline rebuilds the table from the content, so tilted, curled and **unseen layouts** still read
- **~88%** of IDs and dates correct on real photos · **92.5%** on layouts it was never built for · runs on a budget 32-bit phone

### 🏥 [Vital Guardian](https://github.com/Hasan-Waqar/vital-guardian) · multimodal ICU monitoring (final year project, team of 3)
Watches and listens for falls, seizures and distress; raw video and audio never leave the device.
- Vision: YOLOv11n + OpenVINO → MoViNet-A2 fall/seizure classifiers · Audio: YAMNet + Faster-Whisper (English/Urdu)
- Gemini verifies each alert from structured JSON and writes a clinical summary for nurses
- **97.2% accuracy · 1.8% false alarms · 1.31 s alerts.** I owned the audio module and moved inference onto a local GPU

### 📊 [Multimodal RAG](https://github.com/Hasan-Waqar/multimodal-rag) · LLMs, retrieval
Question answering over PDFs with tables and charts, which standard parsers scramble.
- Reads each page as an image (300-DPI OCR); text (MPNet) and image (CLIP) embeddings in ChromaDB
- Retrieve 40 → bge-reranker → top 7 → **4-bit Mistral-7B on a single T4**
- Right source page in the top 5 for every test question (small 3-question evaluation)

### ⚙️ [End-to-End MLOps Pipeline](https://github.com/Hasan-Waqar/mlops-pipeline) · production ML
- Live data ingestion with **schema-change and drift detection**, auto-retraining behind an accuracy gate
- FastAPI in Docker on **AWS EC2** · Prometheus metrics, Grafana dashboard, **7 Slack alert rules**
- GitHub Actions: lint → 19 tests → build → Docker Hub → SSH deploy → health check

### 🔎 [Semantic Product Search](https://github.com/Hasan-Waqar/semantic-product-search) · NLP, ranking
BERT cross-encoder fine-tuned on 200k Amazon ESCI query–product pairs to rank by meaning, not keywords.
**NDCG@5 0.940 · MAP 0.966 · Recall@5 0.953**

### ⚡ [CUDA Neural Network](https://github.com/Hasan-Waqar/cuda-mnist-neural-net) · GPU performance (team of 3)
The same network written four times: C on the CPU → naive CUDA → shared-memory kernels → cuBLAS on tensor cores.
**Training: 48 s → 0.19 s (~255× faster)**, with every step benchmarked.

### More projects
- **[Waste Detection & Segmentation](https://github.com/Hasan-Waqar/taco-waste-detection):** YOLOv8 + attention Res-U-Net on TACO, +45% recall
- **[English → Urdu Translation](https://github.com/Hasan-Waqar/english-urdu-translation):** fine-tuned mBART-50, BLEU 57.2
- **[Secure Chat](https://github.com/Hasan-Waqar/secure-chat-e2e):** end-to-end encrypted chat with its own CA, forward secrecy and signed messages
- **[Budget Tracker](https://github.com/Hasan-Waqar/budget-tracker-app):** full-stack MERN app with JWT cookie auth and admin roles ([live](https://budget-tracker-app-pi-lovat.vercel.app))
- **[Parallel Dynamic Shortest Paths](https://github.com/Hasan-Waqar/dynamic-sssp-parallel):** serial vs OpenMP vs MPI + METIS on large graphs
- **[TORCS AI Driver](https://github.com/Hasan-Waqar/torcs-ai-driver):** neural networks that learn to race from human laps

---

## Tech

**AI / ML:** PyTorch · Hugging Face Transformers · RAG · LLMs · YOLO · CLIP · Whisper · OpenCV · ONNX Runtime · scikit-learn  
**MLOps & backend:** FastAPI · Flask · Node/Express · Docker · Kubernetes · GitHub Actions · AWS · Prometheus · Grafana  
**Apps & data:** React · TypeScript · Kotlin (Android) · PostgreSQL · MongoDB · ChromaDB  
**Languages:** Python · TypeScript/JS · C/C++ · CUDA · Kotlin · Java · SQL

Hiring, freelancing, or building something interesting? I reply to everything.
