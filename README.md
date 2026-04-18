# 📊 RAG Evaluation: Normal RAG vs PageIndex RAG

## 🔍 Overview
This project compares two Retrieval-Augmented Generation (RAG) approaches:

- 🔵 **Normal RAG** (chunk-based retrieval)
- 🌲 **PageIndex RAG** (page-level retrieval)

The goal is to evaluate which method provides better answer quality using a fully offline and reproducible pipeline.

---

## ⚙️ Methodology

### 1. Data Processing
- Input: PDF document (Diet & Nutrition)
- Extracted text using `pdfplumber`

### 2. Chunking Strategy
- Split text into small sentence groups (3 sentences per chunk)
- Improves retrieval precision

### 3. Embedding & Retrieval
- Used `SentenceTransformer (all-MiniLM-L6-v2)`
- Stored vectors in `FAISS`
- Performed cosine similarity search

---

## 🧠 RAG Architectures

### 🔵 Normal RAG
- Retrieves top relevant chunks
- Generates answer from selected chunks
- High precision retrieval

### 🌲 PageIndex RAG
- Retrieves relevant pages instead of chunks
- Uses larger context
- Captures broader information but introduces noise

---

## ✍️ Answer Generation
- Extractive approach (no external LLM)
- Selects most relevant sentence based on keyword overlap

---

## 📏 Evaluation Method

⚠️ Note: No external APIs (OpenAI, Groq, Gemini) were used.

Instead, we used:

- Sentence embeddings
- Cosine similarity

### Metrics:
- Faithfulness  
- Answer Relevancy  
- Context Precision  
- Context Recall  

---


---

## 📌 Key Observations

- Chunk-based retrieval provides **more precise context**
- Page-level retrieval introduces **irrelevant information (noise)**
- Fine-grained retrieval is better than coarse-grained retrieval

---

## 🔮 Future Work

- Implement hierarchical PageIndex retrieval
- Use LLM-based evaluation (RAGAS)
- Add reranking models for better retrieval
- Improve answer generation using generative models

---

## 🛠️ Tech Stack

- Python
- FAISS
- SentenceTransformers
- pdfplumber
- scikit-learn

---

## 🚀 How to Run

1. Upload PDF in Google Colab
2. Run cells sequentially
3. Generate results and evaluation

---

## 👨‍💻 Author

**Siddhu Parasa**

---

## 📌 Note

This project is designed to be:
- Fully offline ✅
- Reproducible ✅
- API-free ✅
