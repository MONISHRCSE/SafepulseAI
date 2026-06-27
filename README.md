# SafePulse AI: Explainable Rare Disease Diagnostic Platform 🧬

<!-- Add your project banner/screenshot here, e.g.: -->
<!-- <img width="1920" height="1080" alt="SafePulse AI Dashboard" src="YOUR_IMAGE_URL_HERE" /> -->

[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Groq](https://img.shields.io/badge/Groq-LLaMA_3.1-F55036?style=for-the-badge)](https://groq.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

> *⚠️ Medical Disclaimer:* SafePulse AI is a research prototype built for educational and hackathon purposes only. It is NOT a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare provider for medical decisions.

🏆 **National Top Finalist — National Level Hackathon**

---

## Problem Statement

- *Diagnostic Delay for Rare Diseases:* Rare diseases (Cystic Fibrosis, Tay-Sachs, Marfan Syndrome, etc.) often take years to diagnose because symptoms overlap heavily with common conditions, and few physicians have direct exposure to them.

- *Black-Box AI in Healthcare:* Most ML diagnostic tools output a label with no reasoning, which limits clinical trust and adoption — doctors need to see *why* a model reached a conclusion, not just *what* it concluded.

- *Fragmented Evidence:* Genomic markers, symptom presentation, and vitals are usually assessed separately rather than correlated into a single, explainable picture.

- There is a need for a *fast, transparent, in-browser diagnostic assistant* that gives doctors a ranked differential diagnosis along with a visual, step-by-step explanation of its reasoning — usable even without constant backend/network dependency.

---

## Project Objective

*SafePulse AI* is a full-stack medical diagnostics platform built to help doctors identify rare diseases through a transparent, explainable AI pipeline.

The platform aims to:
- *Zero-Latency Diagnosis:* Run the entire prediction engine client-side, so doctors get instant results with no server round-trip.
- *Explainable AI (XAI) by Design:* Visualize every diagnosis as a knowledge graph and a step-by-step reasoning timeline, not just a label.
- *Differential Diagnosis Support:* Always return a primary diagnosis plus two alternates, mirroring how clinicians actually think.
- *Conversational Follow-Up:* Let doctors interrogate the result directly through an AI chatbot grounded in the patient's actual data.

---

## Sustainable Development Goals (SDGs)

### SDG 3: Good Health and Well-being
- *Target 3.4 / 3.d:* Improves early detection of rare, often-overlooked diseases and strengthens clinical decision-making capacity, especially where specialist access is limited.

### SDG 10: Reduced Inequalities
- *Target 10.2:* Brings rare-disease diagnostic intelligence to general practitioners and smaller clinics that wouldn't otherwise have access to specialist-level pattern recognition.

---

## Proposed Solution

SafePulse AI uses a *Client-Side Weighted Scoring Engine* paired with a *Graph-Based Explainability Layer* — the prediction logic runs entirely in the browser, with the backend only acting as a secure proxy to the chatbot's LLM.

### Architecture & Workflow:
<img width="1536" height="1024" alt="ChatGPT Image Jun 27, 2026, 10_00_17 PM" src="https://github.com/user-attachments/assets/8b11c0bb-90c8-4c47-afc7-3105bad840a5" />


*High-level system architecture showing the data flow from patient input to explainable diagnosis*

1. *Patient Data Entry:* Doctor enters demographics, vitals (auto-calculated BMI), 10 symptom toggles, and optionally uploads genomic files (VCF/FASTQ).
2. *Weighted Scoring Engine (Client-Side):* Each of the 8 covered diseases has its own weight vector across all symptoms and vitals (e.g., SpO2 < 93% boosts Cystic Fibrosis likelihood; height > 185cm + low BMI boosts Marfan Syndrome).
3. *Score Normalization:* Raw scores are passed through a non-linear boost formula (`adjustedTop = min(98, round(topRaw × 1.5 + 10))`) to sharpen the top prediction's confidence.
4. *Explainability Layer:* Results render as a Neo4j-style interactive SVG knowledge graph plus a 4-step diagnostic timeline (Genomic Match → Symptom Correlation → Graph Traversal → Conclusion).
5. *XAI Doctor ChatBot:* A Groq LLaMA 3.1-powered chatbot, pre-loaded with the active patient's context, answers follow-up questions like "Explain this diagnosis" or "What are the key feature weights?"

---

## 🛠️ Technologies Used

### *Frontend Stack*
- *Framework:* React 19 + Vite
- *Styling:* Tailwind CSS
- *Animation:* Framer Motion
- *Icons:* Lucide React
- *Routing:* React Router v6
- *Visualization:* Custom SVG knowledge graph (no external graph library)

### *Backend Stack*
- *Framework:* Node.js + Express (minimal, single-route proxy server)
- *Role:* Securely forwards chatbot requests to the Groq API, keeping the API key server-side

### *Database & AI*
- *Database/Auth:* Supabase (PostgreSQL) with Row-Level Security — each doctor only sees their own patients
- *AI Model:* Groq API — LLaMA 3.1-8b-instant for the medical chatbot
- *Prediction Engine:* Rule-based, weighted scoring — runs 100% client-side
- *Offline Mode:* localStorage fallback for demo/offline use

---

## 🎯 Key Features

- ✅ *8 Rare Diseases Covered:* Cystic Fibrosis, Tay-Sachs, Wilson's, Huntington's, PKU, Gaucher's, Marfan Syndrome, Pompe Disease
- ✅ *Zero-Latency In-Browser Prediction:* No backend dependency for the core diagnostic engine
- ✅ *Differential Diagnosis Output:* Primary diagnosis + 2 ranked alternates with confidence %
- ✅ *Explainable Knowledge Graph:* Zoomable (0.5x–3x), fullscreen-capable SVG reasoning graph
- ✅ *Animated Confidence Gauge + 4-Step Timeline* for clinical transparency
- ✅ *XAI Doctor ChatBot* grounded in live patient context with suggested follow-up prompts
- ✅ *Genomic File Upload* support (VCF/FASTQ drag & drop)
- ✅ *Secure, HIPAA-Friendly Design* via Supabase Auth + Row-Level Security

---

## 📸 Demo / Screenshots

### 1. Login
<img width="1919" height="965" alt="Screenshot 2026-05-29 115344" src="https://github.com/user-attachments/assets/265042bc-66bb-4019-9f8b-8d1fa935e775" />


### 2. Main Dashboard
The stats bar (Total Patients, Predictions Today, High Confidence Alerts) and the 3-column patient intake form.
<img width="1919" height="969" alt="Screenshot 2026-05-29 115359" src="https://github.com/user-attachments/assets/75c31795-35a6-4a85-9d45-6b4a4e14384f" />


### 3. Knowledge Graph
The Neo4j-style interactive SVG graph that visually explains how the model reached its diagnosis.
<img width="1916" height="968" alt="Screenshot 2026-05-29 115506" src="https://github.com/user-attachments/assets/6081c6c0-e560-424e-ac85-7c544fbeb195" />


### 4. Patient Data
Full historical patient records with clickable rows for quick case review.
<img width="1919" height="962" alt="Screenshot 2026-05-29 115520" src="https://github.com/user-attachments/assets/28494b07-d564-471c-8ae4-cd62a1fddf22" />


### 5. Chatbot Assistant
The XAI Doctor ChatBot, pre-loaded with patient context and suggested follow-up prompts.
<img width="1919" height="973" alt="Screenshot 2026-05-29 115547" src="https://github.com/user-attachments/assets/785accec-4a07-49e9-804d-a2151154f0df" />


---

## 💻 Local Development Setup

### Prerequisites
- Node.js 18+ and npm/yarn
- A Supabase project (PostgreSQL + Auth)
- A Groq API key

### 1. Clone the Repository
```bash
git clone https://github.com/MonishRCSE/SafePulse-AI.git
cd SafePulse-AI
```

### 2. Start the Backend Proxy Server
```bash
cd backend
npm install
cp .env.example .env   # add your GROQ_API_KEY
npm run dev
```
The proxy server will be available at `http://localhost:5000`

### 3. Start the Frontend Application
```bash
cd frontend
npm install
cp .env.example .env   # add your Supabase URL & anon key
npm run dev
```
The application will be available at `http://localhost:5173`

---

## 📊 Project Status

| Domain | Status | Notes |
|:-------|:-------|:------|
| *Frontend* | ✅ *Stable* | Responsive UI, fully functional |
| *Prediction Engine* | ✅ *Active* | Client-side, zero-latency |
| *Knowledge Graph (XAI)* | ✅ *Active* | Zoom/fullscreen SVG graph working |
| *Doctor ChatBot* | ✅ *Functional* | Groq LLaMA 3.1 proxy live |
| *Auth & Patient History* | ✅ *Implemented* | Supabase Auth + RLS |

---

<p align="center">
  <strong>🏆 National Top Finalist</strong><br>
  Built with ❤️ by Monish
</p>
