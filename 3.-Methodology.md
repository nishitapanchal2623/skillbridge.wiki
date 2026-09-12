Date: 24/8/2026 to 29/8/2026

* Hardware & Software Requirements:
> Hardware: Intel Core i7 / AMD Ryzen 7 CPU, 16GB RAM, NVIDIA GPU.

> Software Stack: React.js, Vite, Tailwind CSS, Python, FastAPI, PyTorch, Hugging Face Transformers, scikit-learn, spaCy, Git & GitHub, Recharts.

* System Design (Block Diagram & Data Flow Diagram):
> Block Diagram: Resume Text Input -> Preprocessing & Text Cleaning -> Skill Extraction Engine -> Career Recommendation -> Target Role Selection -> Skill Gap Analysis -> Skill Assessment -> Career Roadmap.

> Data Flow Diagram (DFD): Tracks user payload transmission ({ text, target_role }), backend NLP transformer processing, cosine similarity generation, and dynamic dashboard component rendering.

* Dataset Used:
> Kaggle Resume Dataset.

> Custom Role-Skill Mapping Dataset covering roles:
Data Analyst, Data Scientist, ML Engineer, Python Developer.

* Exploratory Data Analysis & Dataset Visualization:
> Text preprocessing pipeline executing text cleaning, tokenization, stopword removal, and lemmatization on resume data. Visualized skill demand frequencies and role requirements using Power BI dashboards and Recharts components.

* Algorithms / Models:
> DistilBERT / BERT: For entity-based skill extraction from unstructured resume text.

> Sentence-BERT (SBERT): For dense semantic vector representations of skills and roles.

> Cosine Similarity: For computing vector closeness between candidate skills and target job roles.

> Random Forest: For optional candidate role prediction classification.