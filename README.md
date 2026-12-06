# Hi, I'm Nawfal Abdul Malick 👋

**MSc in Artificial Intelligence · Università della Svizzera italiana (USI), 2026**

I build end-to-end AI systems: from research prototypes to production deployments with real latency budgets, CI/CD and monitoring. My work spans computer vision, generative models, LLM agents, MLOps platforms and data engineering. Every project here is fully reproducible and ships with tests.

Open to: ML Engineer · MLOps Engineer · Computer Vision Engineer · NLP Engineer · Data Engineer · AI Agent Engineer · Forward Deployed Engineer · Applied AI roles

📍 Lugano, Switzerland &nbsp;|&nbsp; 🔗 [LinkedIn](https://linkedin.com/in/nawfal-abdul-malick) &nbsp;|&nbsp; 📧 [Gmail](mailto:nawfal1022@gmail.com)

---

## 🌱 Computer Vision & Detection

| Repository | What it is | Highlights |
|---|---|---|
| [aspilanta-fewshot-detection](https://github.com/Nawfal-AI/aspilanta-fewshot-detection) | MSc thesis: rare pest detection from 44 real images using synthetic data generation, YOLOv8 staged transfer learning and CLIP filter | AP@50 = 0.981 on target domain; nine ablations including three that contradicted the design |
| [yolov8-onnx-infer](https://github.com/Nawfal-AI/yolov8-onnx-infer) | Production C++ YOLOv8 inference node for ROS 2 via ONNX Runtime, with interchangeable video-file, webcam and GStreamer input | C++17 · ONNX Runtime · GStreamer appsink · RTSP / V4L2 / Jetson camera pipeline support · CUDA EP fallback · ~30 FPS CPU inference (Apple M2 Pro) · CMake · standalone benchmark CLI · targets NVIDIA Jetson and Qualcomm Dragonwing |
| [forward_clear_ep](https://github.com/Nawfal-AI/forward_clear_ep) | End-to-end ROS 2 autonomous obstacle-clearing robot: DJI RoboMaster EP, OpenCV HSV detection, FSM planner, plow arm, simulated in CoppeliaSim | 100% clearance rate · 0 full stops · HSV < 20 ms/frame; YOLOv8 evaluated as drop-in alternative |
| [yolov8-edge-distillation](https://github.com/Nawfal-AI/yolov8-edge-distillation) | YOLOv8s→YOLOv8n knowledge distillation for edge deployment | 0.9615 mAP@50 at 120.9 FPS, 3.46× smaller; PTQ + ONNX export for Jetson / NPU |
| [Action-Event-Focused-Captioning](https://github.com/Nawfal-AI/Action-Event-Focused-Captioning) | BLIP / ViT-GPT2 / GIT fine-tuned for action-focused image and video captioning | BLEU/METEOR/ROUGE eval before & after fine-tuning; video activity timeline demo |
| [BUDDI-Reproduction](https://github.com/Nawfal-AI/BUDDI-Reproduction) | Reproducibility study of CVPR 2024 paper on 3D social pose estimation via diffusion | 3-phase study; novel mechanistic probes (contact density, prior pullback force) beyond the original paper |
| [Cat-Dog-Classification](https://github.com/Nawfal-AI/Cat-Dog-Classification) | ResNet50 transfer learning binary classifier | 99.20% val accuracy; two-phase fine-tuning (frozen → full) |

---

## 🤖 LLM, Agents & Alignment

| Repository | What it is | Highlights |
|---|---|---|
| [insurance_agent](https://github.com/Nawfal-AI/insurance_agent) | Production LLM agent (RAG + tool calling) for Swiss public health insurance Q&A | LangGraph ReAct · FAISS · FastAPI · Streamlit · MLflow · Docker · AWS ECS · CI/CD; grounded answers in < 2 s |
| [Bank-document-assistant](https://github.com/Nawfal-AI/Bank-document-assistant) | Enterprise RAG assistant for Swiss banking policy documents | LangChain + ChromaDB + Groq; Ragas eval: faithfulness 0.91, overall score 0.87/1.00 |
| [EagleSFT-Bilingual-Dataset-and-LLM-FineTuning](https://github.com/Nawfal-AI/EagleSFT-Bilingual-Dataset-and-LLM-FineTuning) | 536K-example EN-RU bilingual SFT dataset + Qwen2.5 LoRA fine-tuning | End-to-end pipeline: language detection, dedup, translation via Mistral-Small-3.1, quality filtering |
| [DPO-Safety-Alignment-Phi3](https://github.com/Nawfal-AI/DPO-Safety-Alignment-Phi3) | Reproducible DPO + QLoRA safety alignment for Phi-3-mini on a single T4 | Toxicity rate reduced from 0.00326 → 0.000186; training health monitoring + honest NOTES.md |

---

## ⚙️ MLOps, Data Engineering & Platforms

| Repository | What it is | Highlights |
|---|---|---|
| [manipulation-policy-pipeline](https://github.com/Nawfal-AI/manipulation-policy-pipeline) | Shared multi-tenant ML platform for robotics policy learning (BC + Diffusion Policy) | MLflow · automated promotion gates (accuracy/latency/drift) · multi-model FastAPI router · FP16 + ONNX benchmarking · Kubernetes + HPA · Prometheus + Grafana · Evidently drift · Ansible |
| [drone-sensor-pipeline](https://github.com/Nawfal-AI/drone-sensor-pipeline) | End-to-end ML data engineering pipeline on VisDrone2019-DET | Drone image ingestion · synthetic GPS/IMU generation · temporal alignment · curation · versioned WebDataset sharding; Docker + DVC |
| [AI-Resume-Skill-Extractor](https://github.com/Nawfal-AI/AI-Resume-Skill-Extractor) | NLP tool: extracts skills from resume PDFs and scores them against a job description | spaCy + TF-IDF · Streamlit app (live on Community Cloud) · Docker · pytest + GitHub Actions CI |

---

## 🛠 Tech Stack

**Languages** &nbsp; Python · C++ · SQL · Bash  
**Deep Learning** &nbsp; PyTorch · Ultralytics YOLOv8 · HuggingFace Transformers · PEFT · TRL · Diffusers  
**CV & Robotics** &nbsp; OpenCV · GStreamer · ONNX Runtime · ROS 2 · CoppeliaSim 
**LLM / Agents** &nbsp; LangChain · LangGraph · FAISS · ChromaDB · Sentence Transformers · spaCy · Ragas  
**MLOps** &nbsp; MLflow · Docker · Kubernetes · Helm · Ansible · GitHub Actions · AWS ECS  
**Inference & Edge** &nbsp; ONNX · TensorRT · ONNXRuntime · torch.compile · FP16 · INT8 PTQ · NVIDIA Jetson · Qualcomm Dragonwing  
**Data Engineering** &nbsp; WebDataset · DVC · pdfplumber · pandas · NumPy  
**Monitoring** &nbsp; Prometheus · Grafana · EvidentlyAI · CloudWatch  
**APIs & Frontend** &nbsp; FastAPI · Streamlit  
