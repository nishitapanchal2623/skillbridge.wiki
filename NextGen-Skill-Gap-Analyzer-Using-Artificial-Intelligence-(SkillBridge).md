** Welcome
> Welcome to the official documentation wiki of NextGen Skill Gap Analyzer Using Artificial Intelligence (CareerLens / SkillBridge). This wiki contains complete weekly progress logs, system architecture details, implementation modules, testing reports, and project documentation developed throughout the semester.  

> Developed by Mahee B. Trivedi (241106100), Nisheeta G. Panchal (241106110), Meet H. Parajapat (241106124), and Vidhi A. Borse (251206001) under the guidance of Dr. U. M. Patil at R. C. Patel Institute of Technology, Shirpur (Department of Computer Science & Engineering - Data Science).  

> The project focuses on creating an AI-powered web platform that analyzes candidate resumes against target job profiles to identify missing technical skills, recommend suitable career tracks, and provide step-by-step career development roadmaps.
 
---

**Project Overview**
SkillBridge is an AI-powered web platform designed to eliminate keyword-matching limitations in traditional applicant screening systems[cite: 3]. The system parses unstructured resume text, extracts technical skills, recommends matching career tracks, and generates personalized skill gap roadmaps using transformer models[cite: 3].

**Technologies Used**
* **Frontend:** React.js, Vite, Tailwind CSS, Recharts[cite: 3]
* **Backend:** Python, FastAPI, PyTorch, Hugging Face Transformers (BERT, DistilBERT, SBERT)[cite: 3]
* **NLP & ML:** spaCy, scikit-learn (Cosine Similarity, Random Forest)[cite: 3]

---

## 1. Introduction

* **Problem Statement:** Traditional applicant tracking systems rely on exact keyword lookup, missing semantically similar skills and failing to explain missing qualifications[cite: 3].
* **Objectives:** Extract resume skills using NLP, recommend suitable career roles, compare candidate profiles against target roles, identify skill gaps, and provide guidance roadmaps[cite: 3].
* **Application:** Serves as a student self-assessment platform and an automated screening tool for recruiters[cite: 3].

---

## 2. Literature Survey

* **Research Background:** Modern NLP models replace exact keyword matching with semantic vector representations to evaluate applicant context[cite: 3].
* **Existing Systems Reviewed:**
  * Personalized ML-Based Skill Gap System[cite: 3]
  * Skill Gap Analysis Using Machine Learning (Rameshbabu et al., 2025)[cite: 3]
  * SkillLens (BERT/SBERT evaluation)[cite: 3]
* **Limitations:** Prior systems focus solely on basic skill gap identification without offering integrated skill assessment quizzes or step-by-step career roadmaps[cite: 3].

---

## 3. Methodology

* **Requirements:** React.js, Tailwind CSS, Python FastAPI, PyTorch, Transformers, spaCy, and scikit-learn[cite: 3].
* **Datasets:** Kaggle Resume Dataset and custom Role-Skill Mapping Dataset (Data Analyst, Data Scientist, ML Engineer, Python Developer)[cite: 3].
* **Core Algorithms:**
  * **DistilBERT / BERT:** Entity extraction for technical skills[cite: 3].
  * **Sentence-BERT (SBERT):** Dense vector embedding generation[cite: 3].
  * **Cosine Similarity:** Semantic matching between candidate profiles and job roles[cite: 3].

---

## 4. Implementation Details

* **Module 1 (Resume Analysis & Skill Extraction):** Text preprocessing (tokenization, stopword removal, lemmatization) and custom spaCy/BERT NER entity tagging pipeline[cite: 3].
* **Module 2 (Career Recommendation & Skill Gap Engine):** SBERT vector embedding generation and Cosine Similarity comparison against target role datasets[cite: 3].
* **Module 3 (User Interface & Visual Analytics):** Single-page application built with React, Vite, and Tailwind CSS, featuring Recharts skill distribution charts, match cards, and progress bars[cite: 3].

---

**Future Scope & Conclusion**
The NextGen Skill Gap Analyzer bridges the gap between candidate qualifications and industry expectations using transformer-based semantic analysis[cite: 3]. Future updates will incorporate live job description scraping, automated resume enhancement suggestions, and dynamic skill testing quizzes[cite: 1, 3].