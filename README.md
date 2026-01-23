<div id="top">

<!-- HEADER STYLE: CLASSIC -->
<div align="center">


# MOOD TO ACTION RECOMMENDER

<em>Transform Emotions Into Action with Intelligent Insights</em>

<!-- BADGES -->
<img src="https://img.shields.io/github/last-commit/broy9501/Mood_To_Action_Recommender?style=flat&logo=git&logoColor=white&color=0080ff" alt="last-commit">
<img src="https://img.shields.io/github/languages/top/broy9501/Mood_To_Action_Recommender?style=flat&color=0080ff" alt="repo-top-language">
<img src="https://img.shields.io/github/languages/count/broy9501/Mood_To_Action_Recommender?style=flat&color=0080ff" alt="repo-language-count">

<em>Built with the tools and technologies:</em>

<img src="https://img.shields.io/badge/Python-3776AB.svg?style=flat&logo=Python&logoColor=white" alt="Python">

</div>
<br>

---

## Overview

This project implements a  **hybrid, AI-driven, content-based recommendation system** that uses natural language processing to infer a user’s **emotional state** and **intent from free-text input**. Machine-learning models are used for emotion and intent detection, while a rule-guided recommendation engine safely maps these signals to relevant actions. Semantic sentence embeddings are then applied to rank recommendations, producing explainable and context-aware suggestions focused on wellbeing and productivity.

---

## Key Features
- 🧠 **Emotion Detection** using NLP models trained on labelled emotional text
- 🎯 **Intent Classification** to identify user goals (e.g. seeking advice, planning, reflection)
- 🔀 **Hybrid Recommendation Engine**
  - Rule-guided filtering for safety and relevance
  - Content-based recommendation logic
- 🔎 **Semantic Ranking** using transformer-based sentence embeddings
- 💬 **Explainable Recommendations** with human-readable reasons

---

## System Architecture
User Text
↓
Emotion Detection Model
↓
Intent Classification Model
↓
Rule-Based Filtering (Emotion + Intent)
↓
Semantic Similarity Ranking (Sentence Embeddings)
↓
Final Recommendation + Explanation

# Recommendation Approach

### Recommendation Type
- **Content-Based Recommendation System**
- **Hybrid AI System** (ML inference + rule-guided logic)

### Why Hybrid?
- Emotion and intent are inferred using **machine learning models**
- Recommendation decisions are constrained using **explicit rules** to ensure:
  - Explainability
  - Ethical safety
  - Predictable behaviour

This approach reflects how real-world systems operate in **wellbeing, education, and safety-critical domains**.

---

## Technologies Used

- **Python**
- **pandas**
- **scikit-learn**
- **Sentence-Transformers (MiniLM)**
- **Cosine Similarity**
- **Custom NLP Models** for emotion and intent detection

---

## Example Interaction

**User Input**
"I'm worried I won't do well in my exams"

**System Output**
Emotion: anxiety
Intent: seek_advice

Recommendation:
→ Review known material

Explanation:
Reinforces familiar concepts

---

## Dataset Design

The system uses multiple datasets with distinct roles:
- **Emotion Detection Dataset** – maps text to emotional states
- **Intent Dataset (DailyDialog-style)** – maps text to user intent
- **Emotion → Action Dataset** – curated mapping of emotions and action categories
- **Semantic Action Texts** – used for embedding-based ranking

## Evaluation Strategy

- Classification accuracy for emotion and intent models
- Qualitative evaluation of recommendation relevance

---

<div align="left"><a href="#top">⬆ Return</a></div>

---
