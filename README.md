# Hi, I'm Nawfal Abdul Malick 👋

**MSc in Artificial Intelligence · Università della Svizzera italiana (USI), 2026**

I build end-to-end AI systems, from research prototypes to deployable services with tests, CI/CD and monitoring. My work spans computer vision, LLM agents, fine-tuning, MLOps platforms and data engineering. I report what was measured, and say what has not been.

Open to: ML Engineer · MLOps Engineer · Computer Vision Engineer · NLP Engineer · Data Engineer · AI Agent Engineer · Forward Deployed Engineer · Applied AI roles

🔗 [LinkedIn](https://linkedin.com/in/nawfal-abdul-malick) &nbsp;|&nbsp; 📧 [Email](mailto:nawfal1022@gmail.com)

---

## ⭐ Featured

| Repository | What it is | Highlights |
|---|---|---|
| [aerial-track-reid](https://github.com/Nawfal-AI/aerial-track-reid) | Detection, multi-object tracking and person re-identification for drone video, with edge benchmarking and privacy tooling | ByteTrack + FAISS identity gallery · synthetic occlusion IDF1 0.61 → 0.87 (10 seeds) · real VisDrone baseline IDF1 40.02, where the gallery did not help · GStreamer privacy plugin |
| [insurance_agent](https://github.com/Nawfal-AI/insurance_agent) | Multilingual (DE/FR/EN) insurance policy agent with cited answers and four-eyes approval for claim changes | Custom agent loop · hybrid retrieval · citation and number verification · role-based access · tracing · 100+ tests · FastAPI + Streamlit |
| [manipulation-policy-pipeline](https://github.com/Nawfal-AI/manipulation-policy-pipeline) | Small multi-tenant ML platform for robot manipulation policies (BC + Diffusion Policy) | MLflow promotion gates (loss, task success, latency, drift) · multi-model FastAPI router · Helm/Kubernetes with HPA · Prometheus + Grafana · 6.8× single-GPU training speed-up (large workload) |

---

## 🌱 Computer Vision & Robotics

| Repository | What it is | Highlights |
|---|---|---|
| [aspilanta-fewshot-detection](https://github.com/Nawfal-AI/aspilanta-fewshot-detection) | MSc thesis: rare pest detection from 44 real images | Synthetic data + YOLOv8 staged transfer learning + CLIP filter · AP@50 = 0.981 on target domain · nine ablations, three contradicting the design |
| [yolov8-onnx-infer](https://github.com/Nawfal-AI/yolov8-onnx-infer) | C++ YOLOv8 inference node for ROS 2 via ONNX Runtime | C++17 · video file, webcam and GStreamer input · CUDA EP fallback · ~30 FPS on CPU (Apple M2 Pro) · benchmark CLI |
| [yolov8-edge-distillation](https://github.com/Nawfal-AI/yolov8-edge-distillation) | YOLOv8s → YOLOv8n knowledge distillation for edge deployment | 0.9615 mAP@50 at 120.9 FPS · 3.46× smaller · PTQ + ONNX export |
| [forward_clear_ep](https://github.com/Nawfal-AI/forward_clear_ep) | ROS 2 obstacle-clearing robot (RoboMaster EP, CoppeliaSim) | 100% clearance and 0 full stops in simulation · HSV detection < 20 ms/frame · FSM planner |
| [Action-Event-Focused-Captioning](https://github.com/Nawfal-AI/Action-Event-Focused-Captioning) | Team project: action-focused image and video captioning | BLIP / ViT-GPT2 / GIT · BLEU, METEOR, ROUGE before and after fine-tuning |
| [BUDDI-Reproduction](https://github.com/Nawfal-AI/BUDDI-Reproduction) | Reproducibility study of a CVPR 2024 paper on 3D social pose estimation | 3-phase study · mechanistic probes beyond the original paper |
| [Cat-Dog-Classification](https://github.com/Nawfal-AI/Cat-Dog-Classification) | ResNet50 transfer learning classifier | 99.20% validation accuracy · two-phase fine-tuning |

---

## 🤖 LLMs, NLP & Alignment

| Repository | What it is | Highlights |
|---|---|---|
| [Bank-document-assistant](https://github.com/Nawfal-AI/Bank-document-assistant) | RAG assistant for Swiss banking policy documents | LangChain + ChromaDB + Groq · Ragas faithfulness 0.91, overall 0.87 |
| [EagleSFT](https://github.com/Nawfal-AI/EagleSFT-Bilingual-Dataset-and-LLM-FineTuning) | 536K-example EN–RU fine-tuning dataset + Qwen2.5 LoRA | Language detection, dedup, translation, quality filtering |
| [DPO-Safety-Alignment-Phi3](https://github.com/Nawfal-AI/DPO-Safety-Alignment-Phi3) | DPO + QLoRA safety alignment of Phi-3-mini on a single T4 | Toxicity rate 0.00326 → 0.000186 · training health monitoring |
| [AI-Resume-Skill-Extractor](https://github.com/Nawfal-AI/AI-Resume-Skill-Extractor) | Extracts skills from resume PDFs and scores them against a job description | spaCy + TF-IDF · Streamlit · Docker · pytest + GitHub Actions |

---

## ⚙️ Data Engineering

| Repository | What it is | Highlights |
|---|---|---|
| [drone-sensor-pipeline](https://github.com/Nawfal-AI/drone-sensor-pipeline) | ML data pipeline for VisDrone2019-DET | Synthetic GPS/IMU · temporal alignment · blur and duplicate filtering · WebDataset shards · Docker + DVC |

---

## 🛠 Tech Stack

**Languages** &nbsp; Python · C++ · C · SQL · Bash  
**Deep Learning** &nbsp; PyTorch · Ultralytics YOLOv8 · Hugging Face Transformers · PEFT · TRL · Diffusers  
**CV & Robotics** &nbsp; OpenCV · ByteTrack · GStreamer · ROS 2 · CoppeliaSim  
**LLM & Agents** &nbsp; Tool-calling agents · RAG · LangChain · FAISS · ChromaDB · BM25 · Sentence Transformers · Ragas · spaCy  
**MLOps** &nbsp; MLflow · Docker · Kubernetes · Helm · Ansible · GitHub Actions  
**Inference & Edge** &nbsp; ONNX · ONNX Runtime · INT8 quantization · FP16 · TensorRT tooling  
**Data** &nbsp; WebDataset · DVC · pandas · NumPy · pdfplumber  
**Monitoring** &nbsp; Prometheus · Grafana · Evidently  
**APIs & Frontend** &nbsp; FastAPI · Streamlit
