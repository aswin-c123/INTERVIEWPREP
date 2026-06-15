#  AI Interview Preparation Platform

An intelligent, full-stack interview preparation platform that combines adaptive learning, speech AI, and LLM-powered feedback to help students ace their technical and HR interviews.

---

##  Features

### 📊 Adaptive Aptitude Practice (UCB Bandit)
- Practice across 6 topics: Quantitative Aptitude, Logical Reasoning, Verbal Ability, Probability, Time & Work, and Permutations & Combinations
- **Adaptive AI Curated Test** — uses a **Upper Confidence Bound (UCB) bandit algorithm** to intelligently prioritize weak topics
- Cold-start smoothing ensures all topics get initial exposure before exploitation
- Exportable JSON trace to prove adaptivity and model decisions

### 🎤 HR Interview Practice (Speech AI Pipeline)
- Record answers directly in the browser using MediaRecorder API
- Real-time voice visualization during recording
- **Multi-modal AI evaluation pipeline:**
  -  Speech-to-text via **Whisper**
  -  Emotion & voice analysis via **librosa** (energy, pitch, ZCR)
  -  Semantic relevance scoring via **MiniLM** sentence embeddings
  -  LLM scoring & follow-up generation via **Ollama + Mistral**
- Adaptive follow-up questions when answers are partially complete
- Detailed per-question feedback: strengths, improvements, confidence scores

### 💻 Coding Topics Browser
- Browse coding topics with subtopics in a clean modal interface

### 📋 HR Summary Dashboard
- Full interview report stored in **Firebase Firestore**
- Metrics: communication, relevance, tone, completeness
- AI-generated strengths, areas for improvement, and recommendations

### 🔐 Authentication
- Firebase Auth with email/password
- Username-based login (resolved to email internally)
- Persistent sessions via React Context

---

## 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, React Router, Firebase SDK |
| Backend | FastAPI, Python, Uvicorn |
| Speech-to-Text | faster-whisper (Whisper small, CPU) |
| Voice Analysis | librosa, NumPy, soundfile |
| Semantic Similarity | sentence-transformers (MiniLM), scikit-learn |
| LLM Evaluation | Ollama (Mistral model, local) |
| Database & Auth | Firebase Auth + Firestore |
| Audio Processing | ffmpeg |
