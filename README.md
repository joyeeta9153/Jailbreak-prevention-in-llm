# 🧠 Knowledge-Based Query Classification Framework

An intelligent multi-stage system for **classifying and understanding domain-specific queries** using a combination of **regex-based**, **semantic similarity**, and **retrieval-augmented generation (RAG)** techniques.

---

## 🚀 Overview
This project was developed in three progressive phases to enhance query classification accuracy and contextual understanding:

1. **Regex-Based Approach**  
   - Built an initial classifier using handcrafted regular expressions to detect FinTech-related query patterns.  
   - Strength: High precision on known formats.  
   - Limitation: Weak generalization to unseen queries.  

2. **Semantic Similarity Model (SemScor)**  
   - Introduced semantic embedding comparison using **Sentence Transformers**.  
   - Enabled the model to detect contextually similar queries even with varied phrasing.  

3. **Hybrid Framework (Regex + SemScor + RAG)**  
   - Combined rule-based and semantic components into a unified **Hybrid RAG Framework** using **LangChain**, **FAISS**, and **OpenAI embeddings**.  
   - Provides context-aware, explainable, and highly accurate query understanding and retrieval.

---

## 🧩 Tech Stack
- **Languages:** Python  
- **Libraries & Tools:** `Regex`, `Sentence Transformers`, `LangChain`, `OpenAI API`, `FAISS`, `Chroma`, `FastAPI`, `NumPy`, `Pandas`  
- **Framework:** Retrieval-Augmented Generation (RAG)

---

## 🏗️ Project Structure
```

📂 knowledge-based-search-engine
│
├── regex_based/                 # Initial rule-based classifier
│   ├── jailbreak.ipynb
│
├── semantic_similarity/         # SemScor model
│   ├── semscor.ipynb
│
├── hybrid_framework/            # Final hybrid RAG pipeline
│   ├── framework.ipynb
│
├── rag.ipynb                    # Knowledge-based RAG Search Engine
│
└── README.md                    # (You are here)

````

---

## ⚙️ Installation
```bash
# Clone the repository
git clone https://github.com/joyeeta9153/knowledge-base-search-engine.git
cd knowledge-base-search-engine

# Create a virtual environment (optional)
python -m venv venv
source venv/bin/activate  # For Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
````

---

## 🧠 Usage

```bash
# Regex-based approach
jupyter notebook regex_based/jailbreak.ipynb

# Semantic similarity (SemScor)
jupyter notebook semantic_similarity/semscor.ipynb

# Hybrid RAG framework
jupyter notebook hybrid_framework/framework.ipynb
```

---

## 📊 Results

| Phase       | Description                                           | Accuracy |
| ----------- | ----------------------------------------------------- | -------- |
| Regex-Based | Pattern matching using handcrafted rules              |  ~82%    |
| SemScor     | Semantic similarity model using Sentence Transformers |  ~91     |
| Hybrid RAG  | Combined approach with retrieval + LLM reasoning      |  ~98%    |

---

## 🧭 Future Scope

* Integrate reinforcement-based feedback for dynamic prompt improvement
* Expand domain support beyond FinTech
* Add UI via Streamlit or FastAPI dashboard

---

## 🏁 Outcome

Successfully developed a **knowledge-based search and classification framework** capable of accurately identifying, interpreting, and responding to complex user queries with explainable reasoning and high precision.

---

## 📎 Author

**Joyeeta Nath**
📧 [joyeeta9153@gmail.com](mailto:joyeeta9153@gmail.com)
🔗 [GitHub](https://github.com/joyeeta9153)

```
```
