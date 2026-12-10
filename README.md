<!-- TERMINAL HEADER / BANNER -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=38X368&center=true&vCenter=true&width=700&lines=atul%40github+~+%25;%3E+ATUL+SHUKLA;%3E+AI+Engineer+%26+Researcher;%3E+Deep+Learning%2C+Autonomous+Perception+%26+Cloud+Architecture" alt="Terminal Header" />
  </a>
</p>



[![Followers](https://img.shields.io/github/followers/atleekumaar?label=Followers&style=flat-square&color=blue)](https://github.com/atleekumaar?tab=followers)
 [![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/atleekumaar/badge.svg)](https://hub.xerj.org/contributors/atleekumaar)
 [![Profile views](https://komarev.com/ghpvc/?username=atleekumaar&color=blue&style=flat-square)](https://github.com/atleekumaar)
---


## Key Skills & Technologies

** Languages & Web Tech: **
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=sql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

** AI, ML, Deep Learning & Backend: **
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

** Computer Vision, NLP & Robotics: **
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-00FFFF?style=for-the-badge&logo=ultralytics&logoColor=black)
![NLP](https://img.shields.io/badge/NLP-FF6F61?style=for-the-badge)
![ROS2](https://img.shields.io/badge/ROS2-22314E?style=for-the-badge&logo=ros&logoColor=white)

** Data Science & Visualization: **
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

** Cloud & DevOps: **
![AWS](https://img.shields.io/badge/AWS_Cloud-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0089D6?style=for-the-badge&logo=microsoft-azure&logoColor=white)

** Core Competencies & Specializations: **
- ** 3D Perception & Vision: ** SPVCNN, PointNet++, LiDAR, 2.5D Mapping, GridMap25D, Object Detection
- ** Engineering & Architecture: ** Data Structures, System Design, Software Architecture, REST APIs, Database Design, EDA, Feature Engineering
---



## Featured Projects

### [VyaparMitra — AI-Powered Business OS & Multilingual Copilot](https://github.com/atleekumaar/VyaparMitra) | [Live Web App](https://vyaparmitra.onrender.com/)
- **Tech Stack:** Python 3.12, FastAPI, React 19, TypeScript, Tailwind CSS, Scikit-learn, Apache Parquet, Groq LPU, Twilio API, Docker
- **Overview:** Engineered an enterprise-grade, localized business operating system and conversational AI assistant for retail merchants across India. Built real-time financial command centers, hyperlocal peer benchmarking across 6 operational metrics (Repeat Rate, Basket Size, Failure Rate, Growth) with hierarchical fallback, an interactive offline cash ledger, and an automated decision engine for inventory restock alerts, customer churn mitigation, and cross-sell bundling with auditable data evidence.
- **Performance:** Implemented a 100% zero-hallucination multilingual AI Copilot (Hindi, Hinglish, English) with ultra-fast Groq LPU inference (`llama-3.3-70b` / `qwen3.8`), achieving **< 15 ms P95 API response times**, **2.08s end-to-end data pipeline throughput across 10,000+ transactions**, **98/100 Lighthouse performance score**, and **100% pass rate across 173 automated test suites**.

### [Foveated 2.5D LiDAR Mapping for Autonomous Navigation](https://github.com/AmitKumarTripathi123/foveated-lidar-mapping) |[Live Web App](https://foveated-lidar-mapping.vercel.app/)
- **Tech Stack:** Python, C++17, CUDA, PyTorch, SPVCNN, PyBind11, NumPy, Numba, ROS2, SemanticPOSS
- **Overview:** Developed a real-time foveated LiDAR perception pipeline that converts raw 3D point clouds into a variable-resolution 2.5D elevation map with semantic, traversability, confidence, and point-density layers. Implemented distance-adaptive spatial representation with **5 cm resolution (0–10 m), 15 cm (10–40 m), and 50 cm (40–100 m)** to preserve near-field geometric detail while reducing computational overhead at longer ranges, along with semantic segmentation for drivable terrain, static obstacles, and dynamic objects.
- **Performance:** Achieved **23.37 ms production-equivalent end-to-end perception latency (~42.79 FPS)** after native C++/CUDA and FP16 inference optimizations, reducing pipeline latency by **~75% (from 94.10 ms to 23.37 ms)**, accelerating 2.5D grid rasterization by **3.88x** using C++/PyBind11, and maintaining **52.05% semantic mIoU with zero frame drops** across 1,000-frame endurance testing.

### [NEUROSCAN AI-— Brain Tumor MRI & 3D Segmentation Workstation](https://github.com/atleekumaar/neuroscan-ai) | [Live Web App](https://brain-tumor-mri-classifier-gamma.vercel.app/)

- **Tech Stack:** Python, PyTorch, FastAPI, Grad-CAM, HTML/CSS/JS
- **Overview:** Developed a production-quality clinical AI radiology workstation to classify axial brain MRI images into four categories (Glioma, Meningioma, Pituitary, No Tumor) using a custom PyTorch Convolutional Neural Network. Integrated real-time Grad-CAM visual explainability, an interactive DICOM/PACS-style viewer, and automated PDF clinical research report generation.
- **Performance:** Achieved **94.56% test accuracy**, a **0.974 AUC-ROC score**, and **96.2% diagnostic sensitivity** across 1,600 held-out clinical test slices. Delivered real-time forward-pass execution with **~35 ms inference latency** for instant morphological attention visualization.

### [PayPilot — AI-Powered Commerce & Post-Purchase Agent](https://github.com/atleekumaar/paypilot) | [Live Web App](https://paypilot-lac.vercel.app/)
- **Tech Stack:** Python 3, FastAPI, Next.js 14, TypeScript, Groq LLM, PayPal Orders API v2, Channel3 API, Elasticsearch, AG Grid, Bryntum, Docker, Render
- **Overview:** Engineered an autonomous conversational commerce and post-purchase operations agent built for the PayPal AI Hackathon. Designed a multi-step tool-augmented pipeline featuring cross-retailer product discovery across **25,000+ merchants**, hybrid lexical/vector retrieval, mathematical ranking (**0–100 composite scoring**), a strict Human-in-the-Loop policy engine enforcing **6 deterministic safety rules** (**$0 autonomy threshold**), PayPal Sandbox checkout integration, and proactive delivery delay detection with interactive AG Grid and Bryntum tracking dashboards.
- **Performance:** Achieved a **100% pass rate across 207 automated test suites (207/207 passing)**, **100% Postman API verification (18/18 requests, 23/23 `pm.test` assertions passed)**, **0 frontend TypeScript errors**, **< 30 ms merchant inspection fallback latency**, and end-to-end verified PayPal Orders v2 creation and server-side capture settlement (`COMPLETED`).

### [Kimi K3 Architecture Implementation (kimi-k3-toy)](https://github.com/atleekumaar/atleekumaar)
- *Tech Stack:* Python, PyTorch, Transformers, LLMs
- *Overview:* Developed a from-scratch PyTorch implementation of the Kimi K3 LLM architecture, translating complex research paper specifications into functional code without relying on external reference implementations.
- *Performance:* Engineered custom neural network components—including Gated Multi-Head Latent Attention (MLA), Attention Residuals (AttnRes), and Stable Latent Mixture-of-Experts (MoE) layers—to optimize context retention and computational efficiency.


### [Diabetes Health Risk Predictor](https://github.com/atleekumaar/diabetes-prediction-app) | [Live Web App](https://diabetes-prediction-app-1256.streamlit.app/)
- **Tech Stack:** Python, Scikit-learn, SVM, StandardScaler, Streamlit, Joblib
- **Overview:** Developed and deployed an end-to-end medical risk diagnostic web application using Support Vector Machine (SVM) and custom CSS Dark Theme UI. Includes diagnostic parameter metrics and downloadable patient reports.
- **Performance:** Achieved **~77.3% Test Accuracy** with standard feature scaling.
---

## Virtual Experience Programs (Forage) — 2025
Completed industry-recognized virtual job simulations in Software Engineering, AI, Data Science, Cloud Computing, and Cybersecurity:
- **Walmart Global Tech** — Advanced Software Engineering
- **Deloitte Australia** — Data Analytics, Technology & Cybersecurity
- **Amazon Web Services (AWS)** — Solutions Architecture
- **British Airways** — Data Science
- **Tata** — Generative AI Powered Data Analytics
---

## 🎓 Education
- **B.Tech in Computer Science Engineering (Artificial Intelligence)**  
  *University of Lucknow* (Expected 2029)

---



## 📜 Certifications & Achievements
- **CIQ Level 7** — Machine Learning Algorithms
- **Walmart Global Tech** — Advanced Software Engineering (Forage)
- **AWS** — Solutions Architecture (Forage)
- **British Airways** — Data Science (Forage)
- **Tata** — Generative AI Powered Data Analytics (Forage)
- **Deloitte Australia** — Data Analytics, Technology & Cybersecurity (Forage)
-  Successfully completed multiple industry-recognized virtual experience programs from leading global organizations.

---



## 🌐 Connect with Me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/atul-shukla-105341383)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:atulshukla84340@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/atleekumaar)
