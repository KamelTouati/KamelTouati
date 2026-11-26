

<!--
  Kamel Touati — GitHub Profile README
  Repository: https://github.com/KamelTouati/KamelTouati
-->

<div align="center">

# Kamel Touati

### AI Engineer · Applied AI Research · Full-Stack Engineering

**Building, adapting, and deploying AI systems — from data and model development to usable software.**

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://touati-kamel.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-KamelTouati-181717?style=for-the-badge&logo=github)](https://github.com/KamelTouati)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-touati--kamel-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/touati-kamel)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/kamel-touati-bb436b230/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--5330--2123-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0000-5330-2123)

</div>

---

## About

I'm an **AI Engineer** with a State Engineer degree and a Master's in Artificial Intelligence and Data Science from ESTIN, Algeria.

I work across the AI engineering lifecycle: preparing data, developing and adapting models, evaluating performance, building APIs, and integrating AI capabilities into software products.

My work spans **LLMs and NLP, speech AI, computer vision, machine learning, and full-stack engineering**. I also pursue applied research, particularly around low-resource language technology and practical AI systems.

I value first-principles understanding, measurable experimentation, reproducible work, and engineering decisions that account for real-world constraints.

**Current interests**
- Engineering reliable AI-powered applications and backend systems.
- Building and adapting language models for low-resource languages.
- Speech recognition and synthesis for Algerian Arabic (Darja).
- Computer vision, automated data annotation, and intelligent monitoring.
- Connecting research prototypes to usable software.

**Currently open to:** AI/ML engineering opportunities, applied research collaborations, and selected freelance projects.

---

## Selected Work

A selection of projects demonstrating my work across model development, applied research, data engineering, and software delivery.

### 1. Darja-GPT-50M — Language Modeling for Algerian Darja

**A small causal language model trained from scratch for Algerian Arabic.**

Darja-GPT-50M is a 54.8M-parameter autoregressive language model designed specifically for Algerian Darja. Its architecture combines a modern decoder-only Transformer with domain-specific LoRA adapters and inference-time Classifier-Free Guidance.

The project is part of a broader language-technology effort involving corpus curation, tokenizer development, model training, and evaluation.

**Engineering contributions**
- Designed and trained a decoder-only language model from scratch.
- Implemented domain-conditioned low-rank adapters.
- Developed a custom Byte-Level BPE tokenizer.
- Explored domain steering and Classifier-Free Guidance during generation.
- Built a data pipeline around long-form Algerian conversational documents.

**Explore**
- [Model card — Darja-GPT-50M](https://huggingface.co/touati-kamel/darja-gpt-50m)
- [Algerian Darja Corpus](https://huggingface.co/datasets/algerian-nlp/algerian-darja-corpus)
- [Darja Tokenizer](https://huggingface.co/touati-kamel/darja-tokenizer-50m)
- [DziriEval benchmark](https://huggingface.co/datasets/touati-kamel/DziriEval)

<sub>Model size: 54.8M parameters · Corpus: 11,151 documents and approximately 34.3M words.</sub>

### 2. Algerian Darja Speech AI — Whisper ASR

**Adapting foundation speech models to a low-resource dialect.**

This work adapts OpenAI Whisper models to Algerian Arabic using parameter-efficient fine-tuning. The training workflow uses 4-bit QLoRA and a sequential curriculum covering conversational podcasts, storytelling, and cultural narratives.

The project includes model adaptation, audio and text preprocessing, evaluation, and an interactive demonstration.

**Engineering contributions**
- Fine-tuned Whisper Small and Medium for Algerian Darja.
- Developed a sequential streaming training workflow.
- Applied 4-bit quantization and parameter-efficient adaptation.
- Evaluated models across different speech domains.
- Built an interactive demo for model inference and comparison.

**Explore**
- [Whisper Medium — Hugging Face](https://huggingface.co/touati-kamel/whisper-algerian-darja-medium)
- [Whisper Small — Hugging Face](https://huggingface.co/touati-kamel/whisper-algerian-darja-small)
- [Training and demo repository](https://github.com/KamelTouati/whisper-darja-demo)

<sub>Evaluation figures and their dataset-specific conditions are documented in the individual model cards.</sub>

### 3. ForestsGuard — Wildfire Risk Prediction and Detection

**An integrated AI system combining unsupervised risk prediction and computer vision.**

ForestsGuard explores how AI can support wildfire monitoring when historical incident records and manually annotated data are limited.

The framework combines an unsupervised machine-learning ensemble for daily fire-risk estimation with an automated annotation pipeline and YOLO-based fire and smoke detection.

**Engineering and research contributions**
- Applied K-Means, Gaussian Mixture Models, and Isolation Forest to meteorological data.
- Developed an automated labeling workflow using pretrained models and OpenCV.
- Fine-tuned and evaluated YOLOv8, YOLOv10, YOLOv11, and YOLOv12 variants.
- Addressed difficult visual negatives such as fog and industrial smoke.
- Integrated the research into a working web platform.

**Explore**
- [IEEE conference paper](https://ieeexplore.ieee.org/abstract/document/11358126/)
- [YOLOv8s fire detection model](https://huggingface.co/touati-kamel/yolov8s-forest-fire-detection)
- [Forest fire annotation dataset](https://huggingface.co/datasets/touati-kamel/forest-fire-annotations)

<sub>Research publication: ICAAID 2025 · Co-author: Lamia Cheklat.</sub>

### 4. Hadra-TTS — Algerian Darja Speech Synthesis

**Exploring neural text-to-speech systems for Algerian Arabic.**

Hadra-TTS brings together speech-synthesis adaptations and inference workflows for Algerian Darja. The work explores different model families and deployment approaches, including lightweight synthesis.

**Areas of work**
- Neural text-to-speech adaptation.
- Arabic-script and code-switched text processing.
- Voice and speech-quality evaluation.
- Lightweight inference and deployment-oriented experimentation.

**Explore**
- [Hadra-TTS — Kokoro](https://huggingface.co/touati-kamel/Hadra-TTS-kokoro)
- [Hadra-TTS — Piper](https://huggingface.co/touati-kamel/Hadra-TTS-piper)
- [F5-TTS Algerian Darja demo](https://github.com/KamelTouati/f5tts-algerian-darja-demo)

### 5. Applied Software and AI Engineering

Alongside research projects, I develop software systems that connect backend services, data, user interfaces, and operational workflows.

Examples include:
- **MARHABA:** work on a ticketing and digital-management platform for the Office du Complexe Olympique Mohamed Boudiaf.
- **Public-sector information systems:** API integration, authentication workflows, digital services, and information-system requirements.
- **Full-stack platforms:** data-driven web applications for client and organizational needs.
- **RAG and AI applications:** retrieval pipelines, vector databases, and AI-powered application features.

[Explore my portfolio for additional projects and implementation details.](https://touati-kamel.netlify.app/)

---

## Research & Publications

### Conference Paper

**An Integrated AI Framework for Unsupervised Wildfire Risk Prediction and Automated Detection**

Kamel Touati, Lamia Cheklat · 2025 5th International Conference on Applied Automation and Industrial Diagnostics (ICAAID 2025).

The work presents an integrated framework combining unsupervised wildfire-risk prediction from meteorological data with automated fire and smoke detection.

- [IEEE Xplore record](https://ieeexplore.ieee.org/abstract/document/11358126/)
- [DOI: 10.1109/ICAAID68975.2025.11358126](https://doi.org/10.1109/ICAAID68975.2025.11358126)

### Dataset & Technical Research Artifact

**Algerian Darja Corpus: A 34-Million-Word Long-Form Conversational Dataset for Dialectal Language Modeling**

A long-form conversational corpus intended to support research and development in Algerian Darja language modeling.

- 11,151 documents.
- Approximately 34.3 million words.
- Arabic and Latin-script dialectal content, including code-switching.
- [Hugging Face dataset](https://huggingface.co/datasets/algerian-nlp/algerian-darja-corpus)
- [Technical report DOI: 10.5281/zenodo.22723182](https://doi.org/10.5281/zenodo.22723182)

### Research and Evaluation Assets

| Resource | Focus |
|---|---|
| [DziriEval](https://huggingface.co/datasets/touati-kamel/DziriEval) | A 1,000-question benchmark for evaluating LLM understanding of Algerian Darja and cultural context. |
| [DziriAlign](https://huggingface.co/datasets/touati-kamel/DziriAlign) | Preference-alignment data for Algerian Darja. |
| [Algerian Arabic–English Translation](https://huggingface.co/datasets/touati-kamel/algerian-arabic-english-translation-50k) | A 50,000-pair parallel dataset for low-resource translation. |
| [Forest Fire Annotations](https://huggingface.co/datasets/touati-kamel/forest-fire-annotations) | Automatically annotated visual data for fire and smoke detection. |

---

## Technical Expertise

My technical toolkit is organized around the systems I build rather than a flat list of keywords.

### AI, LLMs & NLP
- Transformer architectures and implementation from scratch.
- LLM fine-tuning: LoRA, QLoRA, SFT, and DPO.
- Retrieval-Augmented Generation (RAG) and AI agents.
- Tokenization, domain adaptation, and model evaluation.
- Hugging Face Transformers and model deployment.
- Low-resource language processing and Algerian Darja NLP.

### Speech & Audio AI
- Automatic Speech Recognition (ASR).
- Text-to-Speech (TTS).
- Whisper adaptation and parameter-efficient fine-tuning.
- Audio preprocessing and speech evaluation.
- Neural speech synthesis and inference workflows.

### Computer Vision & Multimodal AI
- Object detection and image segmentation.
- YOLO model families.
- Automated annotation pipelines.
- OpenCV and image-processing workflows.
- Vision Transformers and convolutional architectures.
- Edge-oriented inference and model optimization.

### Machine Learning & Data Science
- PyTorch and Scikit-learn.
- XGBoost and LightGBM.
- Unsupervised learning and ensemble methods.
- Anomaly detection and statistical modeling.
- Data preprocessing, feature engineering, and evaluation.
- NumPy, Pandas, and Polars.

### Backend & Full-Stack Engineering
- Python, FastAPI, and Flask.
- REST APIs and WebSockets.
- TypeScript, JavaScript, React, and Next.js.
- Node.js and Express.js.
- PostgreSQL, MongoDB, and Redis.
- Docker, Git, and CI/CD workflows.

---

## Professional Experience

### AI Engineer — BADIS AI
**November 2026 – Present**

Contributing to the design and development of AI-driven applications and intelligent systems, including backend services, REST APIs, NLP, LLMs, conversational systems, speech technologies, and computer vision.

### IT Consultant — Information Systems
**Office du Complexe Olympique Mohamed Boudiaf, Ministry of Sports**  
**March 2026 – August 2026**

Worked on digital-management systems and public-sector software, including ticketing workflows, API integration, authentication, and information-system development.

### Freelance Full-Stack Developer
**2023 – Present**

Designing and developing data-oriented web applications and full-stack platforms, combining backend services, databases, APIs, and user-facing interfaces.

### AI Research & Engineering Thesis — ESTIN
**February 2025 – September 2025**

Developed the ForestsGuard research and engineering project for wildfire-risk prediction and fire/smoke detection.

### Full-Stack Developer Intern — ESTINUP Incubator
**January 2025 – March 2025**

Contributed to the development of the ESTINUP incubator platform using modern frontend and backend technologies.

[More professional experience and project details →](https://touati-kamel.netlify.app/)

---

## Education

**State Engineer in Artificial Intelligence & Data Science**  
**Master's in Artificial Intelligence & Data Science**  
Higher National School of Computer Science (ESTIN), Algeria  
2020 – 2025

---

## Awards & Activities

- **1st Place — DATA FEST 26**, USTHB, Algiers, 2026.
- **2nd Place — NASA Space Apps Hackathon**, 2023.
- Participation in 6+ hackathons and datathons involving AI, software development, and rapid prototyping.
- DeepLearning.AI coursework in supervised machine learning, advanced learning algorithms, and unsupervised learning.

---

## Connect

I'm interested in building useful AI systems, collaborating on applied research, and contributing to projects involving NLP, speech AI, LLMs, computer vision, and software engineering.

If you're working on a challenging AI or engineering problem, feel free to reach out.

<div align="center">

[![Portfolio](https://img.shields.io/badge/Explore-Portfolio-111827?style=for-the-badge)](https://touati-kamel.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/Connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/kamel-touati-bb436b230/)
[![Hugging Face](https://img.shields.io/badge/Explore-Models%20%26%20Datasets-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/touati-kamel)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:k_touati@estin.dz)

</div>

---

## GitHub Activity

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=KamelTouati&show_icons=true&hide_border=true&theme=transparent)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=KamelTouati&layout=compact&hide_border=true&theme=transparent)

</div>

