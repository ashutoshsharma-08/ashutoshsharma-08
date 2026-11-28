<div align="center">

<img src="profile-photo.jpg" width="140" alt="Ashutosh Sharma">

# Hi, I'm Ashutosh Sharma

**Machine learning researcher · Trustworthy & medical AI · Computer vision · NLP · IoT**
B.Tech CSE (AI & Data Science), final year · Government Hydro Engineering College, Bandla, Bilaspur (H.P.)

[![Portfolio](https://img.shields.io/badge/Portfolio-ashutoshsharma--08.github.io-c1121f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ashutoshsharma-08.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ashutosh-sharma-92458a354)
[![IEEE Paper](https://img.shields.io/badge/IEEE_Xplore-Paper-00629B?style=for-the-badge&logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11400404)
[![Email](https://img.shields.io/badge/Email-Contact_me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ashutosh9015017640@gmail.com)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--2988--3542-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0005-2988-3542)

</div>

---

## 👋 About me

```python
class AshutoshSharma:
    def __init__(self):
        self.name       = "Ashutosh Sharma"
        self.role       = "AI & Machine Learning Researcher"
        self.location   = "Sirmour, Himachal Pradesh, India"
        self.education  = "B.Tech CSE (AI & DS), GHEC Bandla | HPTU Hamirpur | CGPA 8.43 (2023-2027)"
        self.research   = ["Explainable AI", "Uncertainty Quantification", "Medical Imaging",
                           "Computer Vision", "NLP", "Genomic Foundation Models"]
        self.experience = ["Research Intern @ NIT Hamirpur", "AI & ML Intern @ IICT"]
        self.looking_for = "6-month research internship | Jan - Jun 2027"
        self.preparing  = "GATE 2027"
        self.orcid      = "0009-0005-2988-3542"

    def motto(self):
        return "Models that explain themselves, know when they're unsure, and are tested honestly."
```

## 🏆 Highlights

<div align="center">

| 📄 First-author paper | 📰 IEEE Xplore | 🔬 Research internship | 🎓 NPTEL Elite | 🎯 Academics |
|:---:|:---:|:---:|:---:|:---:|
| IEEE SANKALP 2027 | IEEE OCIT 2025 | NIT Hamirpur | IISc Bangalore | CGPA 8.43 |
| Under review | Co-author | DNA foundation models | GenAI & LLMs | Ranked 9th in class |

</div>

---

## 🚀 Featured projects

### 🩺 Explainable AI for Diabetic Retinopathy Grading with Uncertainty-Aware Referral and Resource-Constrained Prioritization
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![timm](https://img.shields.io/badge/timm-MaxViT-555?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-Spaces-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

> First-author research project (team leader). A leakage-controlled pipeline that grades diabetic retinopathy, estimates its own uncertainty, explains its decisions and triages urgent patients.

```text
Quadratic Weighted Kappa      ██████████████████▌░  0.926
Referral Sensitivity          ███████████████████▍  96.7%
Error-detection AUROC         █████████████████▎░░  0.863
Grad-CAM lesion overlap       ██████████████░░░░░░  70.4%  (vs 29.7% by chance)
Urgent cases in top 30%       ███████████████████▍  97.1%
```

- Benchmarked **20 CNN and transformer backbones** under one protocol; MaxViT-Tiny selected
- SHA-256 duplicate audit removed 62 leaking images; test set opened only once
- 5-model ensemble + 20 Monte-Carlo dropout passes for uncertainty-aware referral

🔗 [**Live demo**](https://huggingface.co/spaces/ashutosh-sharma-08/retinaguard-ai) · [**Code**](https://github.com/ashutoshsharma-08/DR-Screening-Dashboard)

---

### 🛡️ VestGuard: Smart Vest for Intelligent Fall Detection
![ESP32-S3](https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white) ![IoT](https://img.shields.io/badge/IoT-Wearable-6a1b9a?style=flat-square) ![Sensors](https://img.shields.io/badge/MPU6050_+_ADXL345-333?style=flat-square)

> Capstone project at GHEC Bandla, team of five led by Arpit Awasthi. A wearable vest that detects sudden falls and slow collapses or faints and alerts caregivers.

```text
Hard-fall detection           █████████████████▎░░  86.6%
Soft-fall & faint detection   ███████████████▏░░░░  76.0%
Total test trials             135
```

- **My contribution:** helped design the circuit (ESP32-S3, motion sensors, buzzer, battery power) and, working with a tailor, the structure of the vest

> Code and hardware design are held privately by the capstone team.

---

### 🛣️ Road Pothole Detection: YOLOv5 / YOLOv8 / YOLOv11
![Ultralytics](https://img.shields.io/badge/Ultralytics-YOLO-111F68?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000?style=flat-square&logo=flask&logoColor=white)

> Comparison of three YOLO families on public and custom mountain-road images from Himachal Pradesh. Published at IEEE OCIT 2025.

```text
mAP@0.5 (custom dataset)      ███████████████████▋  98%
F1-score                      ███████████████████░  0.95
Images                        665 public + 416 custom
```

🔗 [**Code**](https://github.com/ashutoshsharma-08/Pothole-Detection) · [**IEEE paper**](https://ieeexplore.ieee.org/document/11400404)

---

### 📧 Phishing Email Detection  ·  📰 Fake News Detection
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![NLTK](https://img.shields.io/badge/NLTK-154f5b?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

```text
Phishing detection   accuracy   ███████████████████▌  97.95%   F1 98.04%
Fake news (WELFake)  accuracy   ███████████████████▎  96.46%
```

🔗 Phishing: [**Live demo**](https://ai-driven-phishing-email-detection-khqkaep8lwtbr88hhhxvmd.streamlit.app/) · [**Code**](https://github.com/ashutoshsharma-08/AI-Driven-Phishing-Email-Detection)  ·  Fake news: [**Live demo**](https://fake-news-detection-system-a3kk6tyq3rafsuhj7zxman.streamlit.app/) · [**Code**](https://github.com/ashutoshsharma-08/Fake-News-Detection-System)

---

## 💼 Experience

| When | Role | What I did |
|---|---|---|
| Jun – Aug 2026 | **Research Intern**, NIT Hamirpur (CSE), on-site | Reproduced and benchmarked five DNA foundation models: BarcodeBERT, DNABERT-2, DNABERT-S, HyenaDNA, JanusDNA |
| Jun – Jul 2026 | **AI & ML Intern**, IICT, online | Built and deployed the phishing and fake-news detection apps |

## 📚 Research & publications

**ORCID iD:** [0009-0005-2988-3542](https://orcid.org/0009-0005-2988-3542)

| Year | Title | Venue | Role |
|:---:|---|---|---|
| 2026 | Explainable AI for Diabetic Retinopathy Grading with Uncertainty-Aware Referral and Resource-Constrained Prioritization | IEEE SANKALP 2027 (communicated) | 🥇 First author |
| 2025 | [Performance Evaluation of YOLO Variants for Road Pothole Detection](https://ieeexplore.ieee.org/document/11400404) | **IEEE OCIT 2025** | Co-author |
| 2025 | AI and Future Technologies for Interdisciplinary Learning | National Seminar | Co-author |

## 🛠️ Tech stack

<div align="center">

[![Skills](https://skillicons.dev/icons?i=py,cpp,pytorch,sklearn,opencv,flask,docker,git,github,linux,arduino&theme=dark)](https://skillicons.dev)

</div>

| Domain | Tools |
|---|---|
| **ML & DL** | PyTorch · scikit-learn · timm · Hugging Face Transformers · CNNs · Vision Transformers (MaxViT, Swin, ViT) · ensembles |
| **Computer vision** | OpenCV · YOLOv5/v8/v11 · Grad-CAM · medical image analysis |
| **NLP & GenAI** | NLTK · TF-IDF · embeddings · text classification · LLMs · DNA foundation models |
| **Reliable AI** | Uncertainty quantification · MC dropout · deep ensembles · explainable AI · QWK · ROC-AUC · mAP |
| **Deployment & IoT** | Streamlit · Hugging Face Spaces · Flask · Docker · ESP32 · MQTT |
| **Design** | Canva (design & editing) |

## 🎯 Certifications & achievements

- 🎓 **NPTEL Elite**: Fundamentals of Generative AI & LLMs, IISc Bangalore (SWAYAM, 2026), 75%, among 7,532 candidates
- 🤖 **AI-SAMARTHYA ’26**, IIT Mandi with MeitY & IndiaAI (Feb 2026)
- 🔐 **Mobile Device Security Bootcamp**, NIT Hamirpur, ISEA Phase III, MeitY (Mar 2025)
- 🏅 **Best NSS Volunteer (Boys)**, 7-Day Special NSS Camp 2026, NSS Unit, GHEC Bilaspur
- 🥇 **First Prize**, research poster presentation on “AI and Space Exploration”
- 🥈 **2nd Position**, Patriotic Quiz Competition (college level) · 🥉 **3rd Position**, Front-End Design Challenge (college level)
- 📣 Head, Literary Club (CSE Society) · Head, News & Reporting Club

---

<div align="center">

**Open to research internships (Jan – Jun 2027) and AI/ML roles.** Let's talk: [ashutosh9015017640@gmail.com](mailto:ashutosh9015017640@gmail.com)

![Profile views](https://komarev.com/ghpvc/?username=ashutoshsharma-08&label=Profile%20views&color=0b4f8a&style=flat-square)

</div>
