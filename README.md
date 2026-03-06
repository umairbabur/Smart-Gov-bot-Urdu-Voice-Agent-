# ⚖️ Urdu Legal Voice Agent (Legal RAG Oracle)

**An Intelligent, Real-Time Voice Assistant for Pakistani Law.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python)](https://www.python.org/)
[![LiveKit](https://img.shields.io/badge/LiveKit-WebRTC-blueviolet?style=for-the-badge)](https://livekit.io/)
[![Llama 3.3](https://img.shields.io/badge/Model-Llama_3.3_70B-orange?style=for-the-badge)](https://groq.com/)
[![RAG](https://img.shields.io/badge/Architecture-RAG-green?style=for-the-badge)](https://www.pinecone.io/)

The **Urdu Legal Voice Agent** is a state-of-the-art AI assistant designed to provide instant, accurate legal information through natural voice conversations. By combining **Retrieval-Augmented Generation (RAG)** with ultra-low latency voice processing, this agent acts as a conversational "Legal Oracle," bridging the gap between complex legal texts and everyday Urdu speakers.

---

## 🚀 Key Features

* **🎙️ Real-Time Voice Interaction:** Seamless, "human-like" conversation with ultra-low latency.
* **📚 RAG Integration:** Not just a chatbot; it retrieves actual legal precedents and statutes from a specialized vector database.
* **🇵🇰 Multilingual Mastery:** Primarily optimized for **Urdu** and English, ensuring accessibility for the Pakistani legal landscape.
* **⚡ High-Speed Inference:** Powered by Groq for near-instant response generation.
* **🔐 Privacy-First Architecture:** Built on LiveKit’s robust WebRTC infrastructure for secure, encrypted communication.

---

## 🛠️ Technical Stack

### **1. Voice Pipeline (STT & TTS)**
* **Speech-to-Text (STT):** `Deepgram Nova-2` – Selected for its high accuracy in noisy environments and Urdu phonetic support.
* **Text-to-Speech (TTS):** `Deepgram Aura` – Provides human-like vocal cadence and rapid synthesis.

### **2. Intelligence & Reasoning**
* **LLM (The Brain):** `Llama 3.3 70B Versatile` (via **Groq**) – High-parameter model capable of understanding complex legal terminology and logical reasoning.
* **Orchestration:** `LiveKit Agents SDK` – Manages the state of the conversation and the interaction between audio streams and the LLM.

### **3. Knowledge Retrieval (The RAG Stack)**
* **Vector Database:** `Pinecone` – High-performance storage for legal document embeddings.
* **Embeddings:** `SentenceTransformer` – Generates dense vector representations of legal texts to ensure high-relevancy search results.
* **Tool Calling:** The agent uses function calling to query the Pinecone index dynamically during a conversation.

### **4. Infrastructure**
* **Real-time Communication:** `LiveKit` – Industrial-grade WebRTC for audio streaming.
* **Environment:** Python-based asynchronous architecture for non-blocking I/O.

---

## 🏗️ System Architecture

1.  **Audio Input:** User speaks in Urdu/English.
2.  **STT:** Deepgram converts the audio stream into text in real-time.
3.  **Retrieval:** The system searches the **Pinecone Vector DB** for relevant Pakistani laws, acts, or cases.
4.  **Augmentation:** The retrieved legal context is injected into the prompt for **Llama 3.3**.
5.  **Generation:** Groq processes the context and generates a precise, legally grounded response.
6.  **TTS:** Deepgram Aura converts the text back into a natural voice.
7.  **Output:** The user hears the answer via LiveKit’s WebRTC stream.

---

## 🎯 Use Cases

* **Legal Awareness:** Providing citizens with quick access to their rights under the Constitution of Pakistan.
* **Lawyer's Assistant:** Quick citations and research for legal professionals on the go.
* **Education:** Helping law students understand statutes through interactive Q&A.

---

## 📈 Optimization & Performance

* **VAD (Voice Activity Detection):** Fine-tuned to handle natural pauses in Urdu speech patterns.
* **Context Window Management:** Efficient handling of legal documents to ensure the model stays within context limits while maximizing accuracy.
* **Stream Buffering:** Minimized TTFB (Time to First Byte) to ensure no awkward silences during voice interaction.

---

## 📄 License
This project is proprietary and built for legal innovation in Pakistan.

## ✉️ Contact
**Rana Umair Babar Khan** *AI Engineer & Developer* [muasr.site](https://muasr.site)

---
*Empowering the public through AI-driven legal accessibility.*
