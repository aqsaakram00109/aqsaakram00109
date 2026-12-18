<!-- ╔══════════════════════════════════════════════════════════════════╗ -->
<!--                     AQSA AKRAM · GITHUB README                     -->
<!-- ╚══════════════════════════════════════════════════════════════════╝ -->

<div align="center">

<a href="https://github.com/aqsaakram00109">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,2,30&height=240&section=header&text=Aqsa%20Akram&fontSize=54&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=AI%20Researcher%20%26%20Engineer%20%E2%80%A2%20Deep%20Learning%2C%20CV%20%26%20NLP%20%E2%80%A2%20BS%20Artificial%20Intelligence&descAlignY=58&descSize=17" alt="Aqsa Akram" />
</a>

<a href="https://github.com/aqsaakram00109">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=600&color=00F7B5&center=true&vCenter=true&multiline=false&width=780&height=50&lines=Cross-domain+medical+imaging+%26+Grad-CAM+XAI;Verified+enterprise+RAG+with+NLI+claim+gating;Time-series+RUL+%26+ECG+arrhythmia+classification;Leakage-safe+ML%2C+reproducible+benchmarks+%26+BI" alt="typing tagline" />
</a>

<br/>

<p>
  <a href="https://www.linkedin.com/in/aqsa-akram00109/"><img src="https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:aqsaakram00109@gmail.com"><img src="https://img.shields.io/badge/-Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/aqsaakram00109"><img src="https://img.shields.io/badge/-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/BS_AI-5th_Semester-7C3AED?style=flat-square" alt="BS AI" />
  <img src="https://img.shields.io/badge/Focus-DL_%2F_CV_%2F_NLP-00F7B5?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Open_to-International_Research_Internships-7C3AED?style=flat-square" alt="Open to Research Internships" />
  <img src="https://img.shields.io/badge/Based_in-Bahawalpur%2C_Pakistan_%F0%9F%87%B5%F0%9F%87%B0-blue?style=flat-square" alt="Based in Pakistan" />
  <img src="https://komarev.com/ghpvc/?username=aqsaakram00109&style=flat-square&color=00F7B5&label=PROFILE+VIEWS" alt="Profile Views" />
</p>

</div>

---

## 👋 Hi, I'm Aqsa

I'm an **Artificial Intelligence** undergraduate at **Government Sadiq Women University, Bahawalpur**, building end-to-end Deep Learning, Computer Vision, NLP, and Business Intelligence systems. I focus on **leakage-free experimental design**, **explainability & calibration**, and **reproducible benchmarks** across medical imaging, enterprise RAG, time-series prognostics, and cybersecurity.

```yaml
name:      Aqsa Akram
role:      AI Researcher & Engineer
education: BS Artificial Intelligence (5th Semester) @ GSWU Bahawalpur
seeking:   Research Internships in International AI Labs
focus:     [ Deep Learning, Computer Vision, NLP & Verified RAG, Medical & Signal AI, BI & Analytics ]
reach me:  aqsaakram00109@gmail.com
```

---

## 📊 At a glance

<div align="center">

| 🧪 Public projects | 🔬 AI / ML research repos | 📊 BI & Excel dashboards | 📘 Learning handbooks | 🎓 Degree |
|:---:|:---:|:---:|:---:|:---:|
| **14** | **6** | **7** | **1** | **BS AI** |

</div>

---

## 🧪 Featured projects

*Click a repository link to explore methodology, architectures, and reproducible code.*

### Deep learning, medical AI & verified NLP

| Project | What it does | Headline result | Code |
|---|---|---|---|
| **CXR Pneumonia Domain Generalization** | Cross-dataset external validation (pediatric Kermany *n*=5,856 → adult COVID-19 Radiography *n*=11,537) with ResNet-50, DenseNet-121 & EfficientNet-B0, Grad-CAM lung focus & few-shot adaptation | **0.981** external AUROC (**-0.0017** matched gap, ResNet-50) · **0.984** bal. acc at 5% adaptation | [GitHub](https://github.com/aqsaakram00109/cxr-pneumonia-domain-generalization) |
| **VeriRAG Enterprise QA** | 6-stage verified RAG (BM25 + Dense RRF, Cross-Encoder reranking, Flan-T5 generation, claim-level NLI verifier & Gradio UI) | **0.000** unsupported answers (`0.308 → 0.000`) · **1.000** gold containment · **100%** refusal on OOS queries | [GitHub](https://github.com/aqsaakram00109/VeriRAG-Verified-Retrieval-Augmented-Question-Answering-for-Enterprise-Knowledge-Assistants) |
| **GAST-TCN Turbofan RUL** | Leakage-safe Remaining Useful Life prediction on NASA C-MAPSS (`FD001`) with custom sensor-gated temporal CNN, Optuna grouped CV & conformal intervals | **13.72** RMSE / **0.883** R² (`GAST-TCN`) · **13.07** RMSE / **0.894** R² (`HistGB`) | [GitHub](https://github.com/aqsaakram00109/gast-tcn-turbofan-rul) |
| **ECG Arrhythmia Classification** | 5-class AAMI beat classification on MIT-BIH (~109k beats) with custom `ResSE1DNet` (multi-scale stem + SE attention + residual skips), ablations & saliency | **0.9230** Macro-F1 · **98.59%** accuracy · **0.9943** Macro-AUROC (`ResSE1DNet`) | [GitHub](https://github.com/aqsaakram00109/ecg-arrhythmia-classification-mitbih) |

### Cybersecurity, applied ML & handbooks

| Project | What it does | Headline result | Code |
|---|---|---|---|
| **Phishing Detection (`ResAttnNet`)** | Custom `CustomResAttnNet` built from scratch in NumPy (feature-attention gating + SiLU residual skips) on UCI Phishing (11,055 samples, 30 features) | **~96.8%** test accuracy · **~0.994** ROC-AUC · **~1.0%** generalization gap | [GitHub](https://github.com/aqsaakram00109/phishing-detection-resattnnet) |
| **AI Network Intrusion Detection** | Random Forest classification, feature-ablation experiments & 0–100 threat-scoring baseline on CICIoT2023 (489,379 benign & UDP-flood records) | **100%** random-split accuracy (with documented capture-leakage caveats) | [GitHub](https://github.com/aqsaakram00109/ai-network-intrusion-detection) |
| **NumPy, Pandas & Scikit-Learn Handbook** | Structured 4-step hands-on guide (definition, syntax, sample program, real-world telemetry & cybersecurity applications) | Complete interactive reference notebook | [GitHub](https://github.com/aqsaakram00109/NumPy-Pandas-Scikit-Learn-Handbook) |

### Business intelligence & data analytics

| Project | What it does | Key metrics & insights | Code |
|---|---|---|---|
| **Credit Card Performance Dashboard** | Weekly Power BI + SQL + DAX dashboard tracking customer revenue, card tiers, activation & delinquency | **$57M** revenue · **$46M** transactions · **57.5%** activation · **6.06%** delinquency | [GitHub](https://github.com/aqsaakram00109/Power-BI-Dashboard-for-Monitoring-Credit-Card-Performance) |
| **Mobile Sales Dashboard** | Real-time Power BI + DAX + Excel dashboard tracking brand, model, city & payment trends | **PKR 308M** sales · **8,000** units · **2,000+** transactions | [GitHub](https://github.com/aqsaakram00109/Powerbi-Dashboard-For-Monitoring-Mobile-Sales) |
| **Amazon Prime Content Dashboard** | Power BI + DAX/SQL media analytics across release years, ratings, cast & countries | **9,668** titles · **87** countries · **86.09%** TV shows vs. **13.91%** movies | [GitHub](https://github.com/aqsaakram00109/Amazon-Prime-Movies-and-TV-Shows-Dashboard-in-powerbi) |
| **Cryptocurrency Analytics Dashboard** | Interactive Power BI tracker for historical Open/Close, High/Low, Volume & Market Cap across coins and years | Multi-coin volatility & volume surge filtering | [GitHub](https://github.com/aqsaakram00109/Cryptocurrency-Dashboard-in-Powerbi) |
| **Bank Loan Applications Dashboard** | Interactive Excel dashboard (Pivot Tables, Slicers, conditional formatting) for credit-risk segmentation | **14.4k** applications · **$169.02M** funded · **84%** good vs. **16%** bad loans | [GitHub](https://github.com/aqsaakram00109/Bank-Loan-Applications-Dashboard-In-Excel) |
| **HR Analytics Dashboard** | Interactive Excel workforce dashboard covering demographics, leaves, skills, location & department salary | **48% / 52%** gender split · Branch / Head Office / Remote segmentation | [GitHub](https://github.com/aqsaakram00109/HR-Analytics-Dashboard-in-Excel) |
| **Super Store Sales Annual Dashboard** | Excel annual retail sales analysis across age groups, gender, Indian states & e-commerce channels | **~65%** female buyer share · **~50%** orders from 30–49 age group | [GitHub](https://github.com/aqsaakram00109/Surer-Store-Sales-Annual-Dashboard) |

---

## 🛠 Tech stack

<div align="center">

**Languages & Databases**<br/>
<img src="https://skillicons.dev/icons?i=python,mysql&theme=dark" alt="Languages and Databases" /><br/>
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/DAX-F2C811?style=for-the-badge" />

**AI, Deep Learning & NLP**<br/>
<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn&theme=dark" alt="AI and ML Frameworks" /><br/>
<img src="https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/XGBoost-1C3C3C?style=for-the-badge" />
<img src="https://img.shields.io/badge/Grad--CAM_%2F_XAI-6F42C1?style=for-the-badge" />
<img src="https://img.shields.io/badge/RAG_%26_NLI-0D9488?style=for-the-badge" />

**Data Science, BI & Interfaces**<br/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge" />
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" />
<img src="https://img.shields.io/badge/Gradio-F97316?style=for-the-badge" />

**Tools & Environments**<br/>
<img src="https://skillicons.dev/icons?i=git,github,vscode,pycharm&theme=dark" alt="Developer Tools" />

</div>

---

## 🎓 Education

**B.S. Artificial Intelligence**, Government Sadiq Women University, Bahawalpur  
Currently in **5th Semester** · Focusing on Deep Learning, Computer Vision, Natural Language Processing, and Data Analytics alongside academics.

---

## 🚀 Research focus & goals

- **Out-of-Distribution Generalization & XAI:** Auditing medical imaging models under demographic shift, calibration drift, and shortcut learning (`Grad-CAM`, Lung Focus Score).
- **Trustworthy & Verified NLP:** Reducing LLM hallucinations via hybrid retrieval, cross-encoder reranking, calibrated refusal, and NLI claim verification.
- **Signal & Predictive Maintenance AI:** Leakage-safe temporal modeling (`GAST-TCN`, `ResSE1DNet`) with uncertainty quantification and ablation rigor.
- **Collaboration:** Seeking research internships in international AI labs and open-source AI/ML collaborations.

---

## 📈 GitHub at a glance

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=aqsaakram00109&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00f7b5&icon_color=00f7b5&text_color=c9d1d9" alt="GitHub Stats" />
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aqsaakram00109&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00f7b5&text_color=c9d1d9&langs_count=8" alt="Top Languages" />

<br/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=aqsaakram00109&theme=github_dark" width="98%" alt="Profile Summary Card" />

</div>

---

## 🤝 Let's connect

<div align="center">

Interested in AI research internships, academic collaboration, or any of these projects? Feel free to reach out.

<a href="mailto:aqsaakram00109@gmail.com"><img src="https://img.shields.io/badge/Reach_Out-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/aqsa-akram00109/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/aqsaakram00109"><img src="https://img.shields.io/badge/Explore_GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,2,30&height=120&section=footer" alt="Footer" />

</div>
