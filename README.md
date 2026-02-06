# 🧠 Conversational Causal Reasoning System

## 📌 Overview

This project builds a **data-driven conversational analysis system** that explains **why customer escalation events occur** by learning patterns from historical conversational transcripts.

The system:

* Retrieves semantically similar past conversations
* Extracts **causal signals** (repetition, frustration, agent delay)
* Generates **human-readable causal explanations**
* Supports **multi-turn chat with contextual memory**

This solution was developed as part of a **hackathon challenge** focusing on **explainability, reasoning, and conversational intelligence**.

---

## 🧩 Problem Statement

Customer support teams often struggle to understand:

* *Why* customers escalate issues
* *What patterns* lead to repeated complaints
* *How* historical conversations explain current events

The goal is to **move beyond keyword search** and build a system that:

* Learns from conversation history
* Explains escalation causes transparently
* Handles follow-up questions conversationally

---

## 🚀 Features

### ✅ Task 1 — Causal Explanation Engine

* Semantic retrieval using sentence embeddings
* Aggregated causal signal detection
* Evidence-backed explanations
* Explicit, evaluator-friendly output

### ✅ Task 2 — Conversational Chat Mode

* Context memory across turns
* Follow-up query detection
* Consistent reasoning across questions
* Reuses evidence intelligently

---

## 🏗️ Project Architecture

```
Conversational_Transcript_Dataset.json.json
│
├── Data Normalization
│
├── Sentence Embeddings (MiniLM)
│
├── FAISS Vector Index
│
├── Causal Signal Extraction
│   ├── Repetition
│   ├── Frustration (Sentiment)
│   └── Agent Delay
│
├── Task 1: Explanation Engine
│
└── Task 2: Chat Engine with Memory
```

---

## 🛠️ Tech Stack

| Component     | Tool                          |
| ------------- | ----------------------------- |
| Language      | Python 3.9+                   |
| Embeddings    | SentenceTransformers (MiniLM) |
| Vector Search | FAISS                         |
| NLP           | NLTK (VADER Sentiment)        |
| Data Handling | Pandas, NumPy                 |
| Environment   | Google Colab / Local          |

---

##  Environment Setup

### Step 0 — Install Dependencies

```bash
! pip install pandas numpy sentence-transformers faiss-cpu nltk scikit-learn
```

---

## 📂 Dataset Setup

Place the dataset file in the project root:

```
Conversational_Transcript_Dataset.json.json
```

Dataset structure:

```json
{
  "transcripts": [
    {
      "transcript_id": "...",
      "intent": "...",
      "conversation": [
        {"speaker": "Agent", "text": "..."},
        {"speaker": "Customer", "text": "..."}
      ]
    }
  ]
}
```

---

## 🔄 Data Preprocessing

The dataset is normalized by:

* Flattening multi-turn conversations
* Preserving speaker roles
* Creating a searchable text field per transcript

This happens automatically in **STEP 3** of the notebook.

---

## 🧠 Model & Index Construction

### Embeddings

* Model: `all-MiniLM-L6-v2`
* Converts conversations into dense vectors

### Vector Index

* FAISS `IndexFlatL2`
* Enables fast semantic similarity search

---

## 📌 Task 1 — Running the Causal Explanation Engine

### What Task 1 Does

* Retrieves top-K similar transcripts
* Extracts causal signals
* Produces a structured explanation

### How to Run

```python
task1_query = "Why do customers escalate complaints?"
print(causal_explanation(task1_query))
```

### Output Includes

* Why the event occurs
* Causal flow
* Supporting transcript evidence
* Confidence score

---

## 💬 Task 2 — Conversational Chat Mode

### What Task 2 Adds

* Context memory
* Follow-up question handling
* Consistent explanations across turns

### How to Run

```python
print(chat("Why do customers escalate complaints?"))
print(chat("Why does this happen so frequently?"))
```

### Key Improvement

The system **reuses earlier retrieved evidence** instead of restarting reasoning from scratch.

---

## 📊 Evaluation Strategy

### Qualitative Evaluation

* Explanation clarity
* Evidence relevance
* Causal consistency

### Quantitative Signals

* Repetition frequency
* Negative sentiment intensity
* Agent-customer interaction imbalance

### Confidence Metric

```
Confidence = Number of supporting similar transcripts
```

---

## 🧪 Example Output

```
WHY THIS EVENT OCCURS:
• Repeated unresolved customer issues
• Escalating customer frustration
• Delays or lack of resolution by agents

CAUSAL TRACE:
Repeated issue → Frustration → Escalation

Confidence: Supported by 4 similar transcripts
```

---

## 🔍 Key Design Choices

* **No black-box generation** → All outputs are evidence-driven
* **Explainability first** → Clear causal trace
* **Evaluator-friendly outputs** → Explicit task separation
* **Scalable architecture** → Easily extendable to other intents

---

## 📈 Future Enhancements

* Train a supervised escalation classifier
* Add temporal delay modeling
* Integrate agent performance metrics
* UI dashboard for support teams

---

## 👥 Team & Hackathon Submission

* Built for explainable AI evaluation
* Fully reproducible
* Ready for demo & judging
