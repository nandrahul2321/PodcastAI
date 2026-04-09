![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4.16-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Mistral_7B-FF6F00?style=for-the-badge&logo=meta&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1.2-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

# 🎙️ PodcastAI — Podcast Summarization & Key Takeaways Generator

**Transform hours of podcast & YouTube content into concise, actionable summaries — powered by local AI.**

An intelligent, full-stack web application that extracts YouTube transcripts, generates AI-driven summaries & key takeaways, performs sentiment & emotion analysis, detects topics with auto-generated Q&A, and lets users chat interactively with the content — all powered by **Mistral 7B Instruct** running locally via Ollama.

---

## 📑 Table of Contents

- [Why PodcastAI?](#-why-podcastai--real-world-use-case)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture--workflow)
- [Folder Structure](#-folder-structure)
- [Installation & Setup](#-installation--setup)
- [Usage Guide](#-usage-guide)
- [API Endpoints](#-api-endpoints)
- [Screenshots](#-screenshots)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 💡 Why PodcastAI? — Real-World Use Case

> **Problem:** Podcasts and long-form YouTube videos are a goldmine of knowledge, but who has 2+ hours to watch every episode?

| Pain Point | PodcastAI Solution |
|---|---|
| Long videos with no time to watch | ⚡ AI-generated summary in seconds |
| Hard to recall key insights later | 📌 Structured key takeaways (10–15 points) |
| No way to search within a podcast | 💬 Chat with the content — ask anything |
| Language barriers | 🌐 Multi-language support (20+ languages) |
| Need a quick study reference | 📄 One-click PDF report download |

**Ideal for:** Students preparing notes, researchers reviewing content, professionals staying updated, content creators repurposing material, and anyone who values their time.

---

## ✨ Features

### 🔑 Core AI Features

- **🎯 AI-Powered Summarization** — Generates concise paragraph summaries using distributed chunk-based processing with Mistral 7B
- **📌 Key Takeaways Extraction** — Produces 10–15 actionable bullet-point insights per video
- **💬 Interactive AI Chatbot** — Ask follow-up questions about the podcast; answers are grounded in the transcript with confidence scores
- **😊 Sentiment & Emotion Analysis** — Detects sentiment (Positive / Negative / Neutral) and emotions (Excited, Motivational, Serious, etc.) for both transcript and summary
- **🏷️ Topic Detection & Q&A Generation** — Automatically extracts 5 key topics and generates relevant question-answer pairs
- **📊 Accuracy & Confidence Scoring** — LLM-evaluated transcription quality and summary fidelity scores

### 🌐 Multi-Language Intelligence

- **Auto-detection** of transcript language using `langdetect`
- **Localized outputs** — summaries, takeaways, and chat responses in the original language
- **20+ languages supported** including English, Hindi, Marathi, Tamil, Telugu, Bengali, Spanish, French, German, Japanese, Korean, Arabic, and more

### 🛡️ User Management & Security

- **User Authentication** — Secure signup/login with password hashing (Werkzeug)
- **Password Reset via Email OTP** — 6-digit OTP + secure token with 5-minute TTL, rich HTML emails
- **Session Management** — Flask-Login with strong session protection

### 📦 Additional Features

- **📄 PDF Report Export** — Download polished, branded PDF reports with summary, takeaways, sentiment analysis, and accuracy metrics
- **📝 Community Comments** — Add and view comments on any analyzed video
- **📜 User History** — Track all previously analyzed videos
- **⚡ Background Processing** — Sentiment, accuracy, and topic analysis run asynchronously in background threads for instant page loads
- **🔄 Smart Caching** — Re-analysis of the same video is instant (MongoDB cache)
- **🔗 Proxy Support** — Optional Webshare/generic proxy configuration for transcript fetching

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Backend** | Flask 3.1 (Python) | Web framework, routing, API |
| **AI/NLP Model** | Mistral 7B Instruct (via Ollama) | Summarization, sentiment, topics, chat |
| **LLM Orchestration** | LangChain + LangChain-Ollama | Prompt templates, text splitting, model interface |
| **Database** | MongoDB (PyMongo) | Users, summaries, history, chat logs, comments |
| **Transcript API** | YouTube Transcript API | Extract captions from YouTube videos |
| **Language Detection** | langdetect | Auto-detect transcript/query language |
| **PDF Generation** | ReportLab | Professional PDF report creation |
| **Email Service** | SMTP (smtplib) | OTP-based password reset emails |
| **Frontend** | HTML5 / CSS3 / JavaScript | Responsive UI with dynamic interactions |
| **Auth** | Flask-Login + Werkzeug | Session management, password hashing |

---

## 🏗️ System Architecture & Workflow

```
┌────────────────────────────────────────────────────────────────┐
│                         USER (Browser)                         │
│         Paste YouTube URL  →  View Results  →  Chat            │
└─────────────────────────────┬──────────────────────────────────┘
                              │ HTTP
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     FLASK APPLICATION                           │
│                                                                 │
│  ┌──────────┐   ┌──────────────┐   ┌────────────────────────┐   │
│  │  app.py  │   │   home.py    │   │      services/         │   │
│  │ (Auth &  │   │  (Dashboard, │   │  ┌─────────────────┐   │   │
│  │  Routes) │   │   Results,   │   │  │ chat_service.py │   │   │
│  │          │   │   Chat, PDF) │   │  │ output_cleaner  │   │   │
│  └──────────┘   └──────────────┘   │  └─────────────────┘   │   │
│                                    └────────────────────────┘   │
└────────────┬────────────────┬───────────────────┬───────────────┘
             │                │                   │
             ▼                ▼                   ▼
    ┌─────────────┐  ┌───────────────┐   ┌──────────────────┐
    │   MongoDB   │  │  YouTube API  │   │  Ollama (Local)  │
    │             │  │  (Transcript  │   │  Mistral 7B      │
    │  • users    │  │   Extraction) │   │  Instruct        │
    │  • summaries│  └───────────────┘   │                  │
    │  • history  │                      │  • Summarization │
    │  • comments │                      │  • Sentiment     │
    │  • chat_log │                      │  • Topics & Q&A  │
    │  • pw_reset │                      │  • Chatbot       │
    └─────────────┘                      └──────────────────┘
```

### 📋 Processing Workflow

```
YouTube URL
    │
    ▼
┌─────────────────────┐
│ Extract Transcript  │  ← YouTube Transcript API
│ (auto-detect lang)  │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ Chunk Splitting     │  ← LangChain RecursiveCharacterTextSplitter
│ (3000 chars/chunk)  │    (chunk_overlap = 200)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ Async Chunk         │  ← Parallel summarization of each chunk
│ Summarization       │    via Mistral 7B (asyncio.gather)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│ Final Summary       │  ← Combined chunks → structured summary
│ + Key Takeaways     │    with ### Summary and ### Key Takeaways
└─────────┬───────────┘
          │
    ┌─────┴─────┐
    │  INSTANT  │  → User sees results immediately
    │  REDIRECT │
    └─────┬─────┘
          │
          ▼  (Background Thread)
┌─────────────────────┐
│ Sentiment Analysis  │  → Transcript + Summary sentiment
│ Accuracy Scoring    │  → Transcription & summary confidence
│ Topic Detection     │  → 5 topics + Q&A pairs
└─────────────────────┘
```

---

## 📂 Folder Structure

```
PodcastAI/
│
├── app.py                      # Main Flask app entry point
│                                # Routes: auth, login, signup, password reset
│
├── home.py                     # Core blueprint — dashboard, results, chat,
│                                # summarization engine, PDF generation,
│                                # sentiment analysis, topic detection
│
├── db.py                       # MongoDB connection & collection setup
│                                # Indexes: video_id, comments, chat history,
│                                # password reset TTL
│
├── services/
│   ├── __init__.py
│   ├── chat_service.py         # AI chatbot — keyword-based chunk retrieval,
│   │                            # LLM Q&A with confidence scoring
│   └── output_cleaner.py       # Strips markdown artifacts, parses summary
│                                # sections, builds structured API responses
│
├── templates/
│   ├── base.html               # Base layout
│   ├── base_auth.html          # Auth pages base layout
│   ├── base_dashboard.html     # Dashboard base with navigation
│   ├── index.html              # Landing page
│   ├── login.html              # Login form
│   ├── signup.html             # Registration form
│   ├── forgot_password.html    # Password reset — email input
│   ├── verify_otp.html         # OTP verification page
│   ├── reset_password.html     # New password form
│   ├── dashboard.html          # Main dashboard — URL input + recent history
│   ├── results.html            # Analysis results — summary, sentiment, topics
│   ├── chat.html               # Interactive AI chatbot page
│   └── history.html            # User's video analysis history
│
├── static/
│   ├── style.css               # Primary stylesheet
│   ├── new_styles.css          # Additional styles
│   ├── chat_styles.css         # Chat interface styles
│   └── script.js               # Frontend logic — polling, chat, comments
│
├── .env                        # Environment variables (secrets, SMTP config)
├── .gitignore                  # Git ignore rules
├── requirements.txt            # Python dependencies
└── README.md                   # You are here
```

---

## 🚀 Installation & Setup

### Prerequisites

| Requirement | Version | Purpose |
|---|---|---|
| Python | 3.10+ | Runtime |
| MongoDB | 4.4+ | Database |
| Ollama | Latest | Local LLM server |
| Git | Any | Version control |

### Step 1 — Clone the Repository

```bash
git clone https://github.com/nandrahul2321/PodcastAI.git
cd PodcastAI
```

### Step 2 — Create & Activate Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Install & Start Ollama

```bash
# Install Ollama from https://ollama.com/download
# Then pull the Mistral 7B model:
ollama pull mistral:7b-instruct

# Start the Ollama server:
ollama serve
```

### Step 5 — Start MongoDB

```bash
# Ensure MongoDB is running on localhost:27017

# Windows (if installed as service — usually auto-starts)
net start MongoDB

# macOS / Linux
sudo systemctl start mongod
```

### Step 6 — Configure Environment Variables

Create a `.env` file in the project root:

```env
SECRET_KEY=your-secret-key-here
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=mistral:7b-instruct

# Optional — Email for password reset
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
FROM_EMAIL=your-email@gmail.com

# Optional — Proxy for transcript fetching
# PROXY_USERNAME=
# PROXY_PASSWORD=
# PROXY_URL=
```

### Step 7 — Run the Application

```bash
python app.py
```

🎉 Open your browser at: **http://127.0.0.1:5000**

---

## 📖 Usage Guide

### 1. 🔐 Create an Account

- Navigate to the landing page and click **Sign Up**
- Enter your email, username, and password
- Log in with your credentials

### 2. 🎬 Analyze a Video

- On the **Dashboard**, paste any YouTube video URL
- Supported URL formats:
  - `https://www.youtube.com/watch?v=VIDEO_ID`
  - `https://youtu.be/VIDEO_ID`
  - `https://www.youtube.com/shorts/VIDEO_ID`
  - `https://www.youtube.com/embed/VIDEO_ID`
  - `https://www.youtube.com/live/VIDEO_ID`
- Click **Analyze** — the summary appears instantly

### 3. 📊 View Results

- **Summary** — A concise paragraph overview
- **Key Takeaways** — 10–15 bullet-point insights
- **Sentiment & Emotion** — Automatically loaded via background analysis
- **Accuracy Scores** — Transcription and summary confidence levels
- **Topics & Q&A** — Key discussion topics with generated questions

### 4. 💬 Chat with the Content

- Click **Chat** on the results page
- Ask any question about the podcast
- The AI responds with context-grounded answers and confidence scores

### 5. 📥 Download PDF Report

- Click **Download PDF** on the results page
- Receive a professionally formatted report with all analysis data

---

## 🔌 API Endpoints

### 🔑 Authentication

| Method | Endpoint | Description |
|---|---|---|
| `GET / POST` | `/signup` | User registration |
| `GET / POST` | `/login` | User login |
| `GET` | `/logout` | Logout current user |
| `GET / POST` | `/forgot-password` | Request password reset OTP |
| `GET / POST` | `/verify-otp` | Verify 6-digit OTP |
| `GET / POST` | `/reset-password?token=TOKEN` | Set new password |

### 📊 Core Analysis

| Method | Endpoint | Description |
|---|---|---|
| `GET / POST` | `/dashboard` | Main dashboard — submit YouTube URL |
| `GET` | `/results/:video_id` | View summary, sentiment, topics |
| `GET` | `/analysis-status/:video_id` | Poll background analysis progress (JSON) |
| `GET` | `/download-pdf/:video_id` | Download PDF report |

### 💬 Chat & Interaction

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/chat-page/:video_id` | Chat interface page | — |
| `POST` | `/chat` | Send message to AI chatbot | `{ "message": "...", "video_id": "..." }` |
| `GET` | `/chat-history/:video_id` | Fetch Q&A history (JSON) | — |

### 💬 Comments

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `GET` | `/comments/:video_id` | Fetch comments (JSON) | — |
| `POST` | `/comments` | Add comment | `{ "video_id": "...", "comment_text": "..." }` |

### 📜 History

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/history` | User's analyzed video history |

---

## 📸 Screenshots

### 🏠 Landing Page
![Landing Page](screenshots/landing.png)

### 📊 Dashboard
![Dashboard](screenshots/dashboard.png)

### 📝 Results Page
![Results Page](screenshots/results.png)

### 💬 Chat Interface
![Chat Interface](screenshots/chat.png)

### 📄 PDF Report
![PDF Report](screenshots/pdf_report.png)

### 📜 History Page
![History Page](screenshots/history.png)

---

## 🔮 Future Enhancements

- [ ] 🎤 **Direct Audio Upload** — Support for uploading MP3/WAV files with Whisper-based transcription
- [ ] 📊 **Visual Analytics Dashboard** — Charts and graphs for sentiment trends, topic distribution
- [ ] 🔗 **Spotify & Apple Podcasts Integration** — Fetch episodes directly from podcast platforms
- [ ] 🧠 **RAG (Retrieval-Augmented Generation)** — Vector-based retrieval using FAISS/ChromaDB for more accurate chat responses
- [ ] 👥 **Collaborative Workspaces** — Share summaries and notes with team members
- [ ] 📱 **Progressive Web App (PWA)** — Mobile-friendly offline-capable version
- [ ] 🔄 **Model Selection** — Allow users to choose between different LLMs (Llama 3, Gemma, Phi-3)
- [ ] 📧 **Email Summary Delivery** — Schedule and receive summaries via email
- [ ] 🏷️ **Bookmarks & Tags** — Organize and categorize saved summaries
- [ ] 🌍 **Real-Time Translation** — Translate summaries into any target language on demand

---

## 🤝 Contributing

Contributions are welcome! Follow these steps:

1. **Fork** the repository
2. **Create** a feature branch
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit** your changes with clear messages
   ```bash
   git commit -m "feat: add your feature description"
   ```
4. **Push** to your fork
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Open a Pull Request** with a detailed description of your changes

### 📌 Contribution Guidelines

- Follow PEP 8 for Python code style
- Write meaningful commit messages ([Conventional Commits](https://www.conventionalcommits.org/))
- Add comments/docstrings for complex logic
- Test your changes locally before submitting
- Update the README if your changes affect setup or usage

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 Rahul

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 👨‍💻 Author

**Rahul**

- 🔗 GitHub: [nandrahul2321](https://github.com/nandrahul2321)
- 📧 Email: nandrahul2321@gmail.com
- 💼 LinkedIn: [Rahul Nand](https://www.linkedin.com/in/rahul-nand-9a1362292/)

---

> ⭐ **If you found this project useful, consider giving it a star!**

Built with ❤️ using Flask, Mistral 7B, and MongoDB
