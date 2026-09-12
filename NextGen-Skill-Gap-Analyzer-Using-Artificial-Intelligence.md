# NEXTGEN SKILL GAP ANALYZER USING ARTIFICIAL INTELLIGENCE (SKILLBRIDGE)

## Welcome

Welcome to the official documentation wiki of **SkillBridge: NextGen Skill Gap Analyzer Using Artificial Intelligence**. This wiki contains complete weekly progress logs, system architecture details, implementation modules, testing records, and project documentation developed throughout the semester.

The project focuses on creating an AI-powered web platform that analyzes candidate resumes against job specifications to identify missing technical skills and generate personalized career development roadmaps.

---

# Project Overview

SkillBridge is a web application designed to eliminate keyword-matching limitations in traditional applicant screening systems. The platform enables users to:

* Upload or paste resume text and target job roles
* Parse structured profiles (skills, education, experience, projects) using NLP
* Extract skill requirements from job descriptions automatically
* Compute semantic match scores and isolate missing technical or soft skills
* View interactive skill category distributions and match analytics
* Access personalized learning recommendations to close identified skill gaps

---

# Technologies Used

| Technology | Purpose |
| --- | --- |
| React 18 | Frontend UI Framework |
| Vite | Fast Build Tool & Development Server |
| Tailwind CSS v3 | Responsive Utility-First Styling |
| React Router v6 | Client-Side Navigation & Protected Routing |
| Recharts | Interactive Data & Skill Visualization |
| Python / FastAPI | AI Services & Machine Learning API Backend |
| PyTorch / Transformers | Sentence Transformers (`all-MiniLM-L6-v2`) |
| spaCy | Custom Named Entity Recognition (NER) for Skill Parsing |
| MongoDB | Database for Profiles, Roles & Course Repositories |

---

# Project Features

* Secure Token-Based Route Protection
* Multi-Format Resume & Text Parsing
* Automated Named Entity Recognition (NER)
* Semantic Vector Cosine Similarity Engine
* Color-Coded Skill Match Cards & Progress Indicators
* Category-Wise Skill Analytics Bar Charts
* Personalized Course & Learning Path Recommendations
* Clean Empty States, Loading Spinners, & Mobile-Responsive Design

---

# Weekly LogBook

## Phase 1 — Planning & Research

* [[Week 01: Project Group Formation and Initial Brainstorming|LogBook/Week_01]]
* [[Week 02 & 03: Topic Finalization and Structural Strategy|LogBook/Week_02-03]]
* [[Week 04: Requirement Gathering and Literature Survey|LogBook/Week_04]]

---

## Phase 2 — System Design

* [[Week 05: Designing System Architecture and User Experience Flow|LogBook/Week_05]]
* [[Week 06 & 07: Hardware/Software Specifications and DFD Modeling|LogBook/Week_06-07]]

---

## Phase 3 — Development & Implementation

* [[Week 08: Frontend Scaffolding, Navigation, and Route Security|LogBook/Week_08]]
* [[Week 09 & 10: NLP Parsing Pipeline and AI Match Engine Integration|LogBook/Week_09-10]]
* [[Week 11 & 12: Profile Dashboard, Chart Visualization, and Recommendations UI|LogBook/Week_11-12]]

---

## Phase 4 — Testing & Finalization

* [[Week 13: System Testing, Error Handling, and Route Guard QA|LogBook/Week_13]]
* [[Week 14: Results Evaluation, Precision Metrics, and Project Monitoring-III|LogBook/Week_14]]
* [[Week 15: Final Report Writing, IEEE Reference Formatting, and Conclusions|LogBook/Week_15]]

---

# System Modules

## Authentication & Route Guard Module

* User Signup & Login Interface
* Token Verification (`ProtectedRoute.jsx`)
* Session Storage Management

## Resume Parsing & Extraction Module

* Multi-Line Text Sanitization & Input Processing
* Custom spaCy NER Pipeline for Entity Tagging
* Profile Structuring (Skills, Experience, Education, Projects)

## AI Skill Gap Analysis Module

* Transformer-Based Vector Embedding Generation
* Cosine Similarity Matching Algorithm
* Missing vs. Matching Skill Classification Engine

## Visualization & Recommendation Module

* Recharts Skill Category Distribution Chart
* Match Percentage Metric Cards
* Tailored Learning Path & Course Mapping Engine

---

# Future Scope

* Live Job Description Scraping from Recruitment APIs
* Automated Interactive Skill Assessment & Quiz System
* AI-Powered Resume Enhancement and Bullet-Point Optimizer
* Multi-Language Resume Extraction Support
* Enterprise Recruiter Candidate Evaluation Dashboard

---

# Conclusion

The NextGen Skill Gap Analyzer (SkillBridge) replaces exact keyword lookup with transformer-based NLP evaluation to resolve disparities between applicant qualifications and job requirements. By automating skill extraction, calculating semantic vector similarities, and generating actionable course recommendations, the system provides job seekers with career guidance while streamlining candidate evaluation for recruiters.
