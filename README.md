# Hyunna Kim 🌿

### AI Engineer | LLM Agents & Machine Learning

AI engineer with a bioinformatics background. I have taken an EEG-based machine learning model into commercial health screening services, and I now build LLM agents.

- 📧mail: hna12@naver.com
- 🖊️ [Study Blog](https://yoda-it-study.tistory.com)
- 📄 [CV](https://docs.google.com/document/d/1RjJtCJowTMjkf2Udt52DWAVgpS3VkVfJ/edit?usp=sharing)

---

## Experience

### iMediSync Inc. | Researcher

**Mar 2023 – Aug 2025 | EEG-based brain health company, Seoul**

- **Anxiety classification model (commercialized):** Built a soft-voting ensemble of four tree-based models on 382 QEEG features (962 samples). Test F1: 0.89 (normal), 0.87 (anxiety). Presented at OHBM 2025.
- **EEG trend analysis model:** Modeled EEG changes over repeated measurements with cubic polynomial regression and a conditional outlier rule.
- **Research data automation:** Automated upload, extraction, and group analysis with Selenium, cutting a multi-hour task to minutes.

---

## Featured Project

### IT Helpdesk AI Agent

**🏆 First Prize, H-Agent Challenge 2026 | Hanwha Systems training program capstone | Team of 6 | Oct – Nov 2026**

An AI helpdesk that answers repeated IT inquiries and routes unresolved or urgent ones to staff as Jira tickets.

**My contributions**

- Designed and implemented the AI decision flow with LangGraph and the Claude API: the LLM proposes category and action, and server rules finalize urgency.
- Validated LLM outputs against a JSON schema, with one retry and escalation to staff on failure.
- Added a grounding check that drops any quote not found verbatim in the retrieved documents.
- Masked sensitive data before storage and before sending text to the LLM.

**Results**

- Second-stage LLM latency: 9.8s → 5.2s, with no accuracy loss on re-evaluation
- Correct answers on 15 error-focused re-test cases: 1 → 12
- Final evaluation: 100% classification, 98% urgency, and 74% routing accuracy (88% excluding cases where the agent asked a clarifying question)

**Tech:** Python, FastAPI, LangGraph, Claude API, BGE-M3, pgvector, Cross-Encoder

---

## Earlier Projects

| Project | Date | What I did | Technologies |
| --- | --- | --- | --- |
| [LG Chem Instance Segmentation Competition](https://github.com/hna12/LG_instance_segmentation_contest) | Jul – Aug 2022 | Team of 4, 7th of 62 teams. Improved the score from 0.576 to 0.624 | MMDetection, Cascade Mask R-CNN |
| [VinBigData Chest X-ray Detection](https://github.com/hna12/Chest_X-ray_object_detection_project) | Jun – Jul 2022 | Team of 4. Ran the Faster R-CNN experiments | **Faster R-CNN**, YOLOX, EfficientDet |
| [Diet Service Object Detection](https://github.com/hna12/Diet_service-Object_detection) | May 2022 | Food object detection | YOLOv4 |
| [Dog Image Classification](https://github.com/hna12/Dog_image_classification) | Apr 2022 | Image collection and classification | Selenium, ResNet50 |
| [Where to Go for Lunch in Seongsu](https://github.com/hna12/Where_to_go_for_lunch_in_seongsu) | Mar 2022 | Crawled five review platforms and standardized their rating scales | BeautifulSoup |

---

## Tech Stack

**LLM & AI Agents:** LangGraph, Claude API (Structured Output), RAG (BGE-M3, pgvector, cross-encoder reranking)

**Machine Learning:** scikit-learn, XGBoost, LightGBM, CatBoost, PyTorch, TensorFlow, MMDetection, OpenCV

**Programming & Development:** Python, R, SQL (MySQL), FastAPI, pytest, Git, Linux shell, MATLAB

**Data:** Pandas, NumPy, SciPy, Matplotlib, Seaborn, Selenium, BeautifulSoup

**Bioinformatics:** PLINK (GWAS, genotype quality control, linkage disequilibrium)

---

## Education & Training

**Soongsil University**

- M.S. in Bioinformatics, Statistical Genetics Lab (Mar 2020 – Feb 2022)
  - Thesis: *Splicing eQTL and Alternative Polyadenylation in Human Cerebellum*
- B.S. in Systems Biomedical Science (Mar 2016 – Feb 2020)

**Training**

- Intelligent (AI) Agent-Based Service Development Program, Hanwha Systems (Sep – Nov 2026)
- Big Data-based Deep Learning Bootcamp, Alpaco (Mar – Sep 2022)

**Certifications:** SQLD (2024), ADsP (2022)
