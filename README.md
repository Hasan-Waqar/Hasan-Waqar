# Hi, I'm Hasan 👋

I'm an AI engineer in Islamabad. What I like most is the part after the notebook:
getting a model to work on messy real-world input, run on the hardware you actually
have, and fit into an app that people can use.

I've shipped production web apps (MERN, Laravel) in industry and built ML systems
ranging from multimodal patient monitoring to an offline OCR app that runs on a
budget Android phone. CS, FAST-NUCES (3.51 CGPA, 2× Dean's List).

**Looking for:** remote or overseas AI/ML engineering roles, and freelance work
where AI meets a real product.

---

## Selected work

### 📄 [Offline ID-Document Reader (Android)](https://github.com/Hasan-Waqar/bform-reader)
Takes a phone photo of a handwritten or printed registration document and turns it
into checked, structured data, fully offline.
- Custom CRNN models (CNN + BiLSTM + CTC) in PyTorch → ONNX, running on-device
- OpenCV pipeline that rebuilds the table structure from the content, so it copes
  with tilted, curled and unseen layouts
- Urdu/Sindhi name reader trained on synthetic HarfBuzz-rendered text plus self-training
- **~88%** of ID numbers and dates read correctly on 45 hand-labelled real photos;
  **92.5%** on layouts it was never built for; runs on a budget 32-bit phone
- Kotlin app, training tools and synthetic test documents in the repo (trained models and real data not included)

### 📊 [Multimodal RAG for Documents with Tables](https://github.com/Hasan-Waqar/multimodal-rag)
Standard PDF parsers scramble tables, so this pipeline doesn't parse them: it reads
the page as an image.
- 300-DPI page renders → EasyOCR, text and CLIP image embeddings in ChromaDB
- Retrieve 40, rerank with bge-reranker, answer from the top 7 with 4-bit Mistral-7B on a single T4
- The reranker fixed vocabulary mismatch ("Deadlines" vs "Schedule of Deliverables")
- Right source page in the top 5 for every question (Precision@5 = 1.0, small 3-question test)

### 🏥 [Vital Guardian: ICU Monitoring](https://github.com/Hasan-Waqar/vital-guardian) (final year project, 3-person team)
A system that watches and listens for falls, seizures and distress in ICU patients,
with all raw video and audio processed locally. Only structured events ever leave
the device.

**What we built:**
- **Vision:** YOLOv11n + OpenVINO person detection feeding MoViNet-A2 classifiers for
  falls (16-frame clips) and seizures (64 frames), with a MediaPipe kinematic safety net
- **Audio:** YAMNet distress classification mapped to a 4-tier severity scale,
  English + Urdu keyword spotting with Faster-Whisper, and a Silero VAD "visitor mode"
  that pauses transcription during conversations
- **Reasoning:** Gemini verifies each candidate alert from structured JSON, then
  enriches confirmed ones into a clinical report
- **App:** FastAPI backend, PostgreSQL, live WebSocket dashboard for nurses

**My role:** led the audio module end to end and worked across vision, the LLM
verification layer and integration.

**Results** (public and simulated data, not a clinical trial):
97.2% accuracy and 1.8% false-alarm rate across 150 scenarios · fall F1 0.828 ·
seizure recall 88% · audio distress F1 0.889 · 1.31s mean end-to-end latency.
Fusing vision, audio and the LLM layer cut false alarms from 26.7% (vision-only
baseline) to 1.8%.

### ⚡ [CUDA Neural Network: 48 s → 0.19 s](https://github.com/Hasan-Waqar/cuda-mnist-neural-net)
An MNIST neural net rewritten four times: plain C on the CPU, naive CUDA kernels,
batched shared-memory kernels, then cuBLAS on tensor cores (TF32) with CUDA streams.
Training went from **48.0 s to 0.188 s, about 255× faster**, and every step is benchmarked.
*(3-person team)*

### ♻️ [Waste Detection & Segmentation](https://github.com/Hasan-Waqar/taco-waste-detection)
YOLOv8 and a from-scratch Attention Res-U-Net on the TACO litter dataset. Augmentation
plus test-time augmentation lifted recall by **~45%** (0.232 → 0.335) and mAP@50
from 0.208 to 0.281. *(2-person team)*

### 🔎 [Semantic Product Search](https://github.com/Hasan-Waqar/semantic-product-search)
BERT cross-encoder fine-tuned on 200k Amazon ESCI query–product pairs.
NDCG@5 0.940, MAP 0.966.

### More
- **[MLOps Pipeline](https://github.com/Hasan-Waqar/mlops-pipeline):** drift detection and auto-retraining, FastAPI on AWS EC2, Prometheus + Grafana + Slack alerting, GitHub Actions CI/CD
- **[English→Urdu Translation](https://github.com/Hasan-Waqar/english-urdu-translation):** fine-tuned mBART-50 on 22k sentence pairs, validation BLEU 57.2
- **[Secure Chat](https://github.com/Hasan-Waqar/secure-chat-e2e):** end-to-end
  encrypted chat with its own CA, forward secrecy and signed messages
- **[Budget Tracker](https://github.com/Hasan-Waqar/budget-tracker-app):** full-stack
  MERN app, [live](https://budget-tracker-app-pi-lovat.vercel.app)

---

## Tools I use

**AI/ML:** PyTorch, Hugging Face Transformers, ONNX Runtime, OpenCV, Tesseract/EasyOCR,
YOLO, CLIP, Whisper, ChromaDB, scikit-learn  
**Backend & infra:** FastAPI, Flask, Node/Express, Laravel, Docker, Kubernetes, GitHub Actions  
**Apps:** React, TypeScript, Kotlin (Android), PostgreSQL, MongoDB  
**Languages:** Python, TypeScript/JS, C/C++, CUDA, Kotlin, Java, PHP, SQL

## Say hi
📧 hasanwaqar13.9.3@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/hasan-waqar)

Hiring, freelancing, or building something interesting? I reply to everything.
