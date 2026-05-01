# 🧠 AI Resume Skill Matcher & Career Assistant

An **AI-powered Resume Analysis, Matching & Optimization System** that evaluates resumes against job descriptions using NLP, semantic similarity, ATS rules, and LLM-based enhancements.

---

# 📌 Table of Contents

* Overview
* Features
* System Architecture
* Tech Stack
* Project Structure
* Installation Guide
* Usage Guide
* Core Modules Explained
* AI & ML Components
* API Endpoints
* Reports Generation
* Chatbot System
* Database Schema
* Screenshots (Add yours)
* Deployment Guide
* Future Enhancements
* Author

---

# 🔍 Overview

The **Resume Skill Matcher** is a full-stack AI system designed to:

* Analyze resumes using NLP
* Match them with job descriptions
* Provide ATS-based scoring
* Identify missing skills
* Suggest improvements
* Generate AI-powered resume rewrites
* Provide interactive chatbot assistance

This system simulates a **real-world ATS (Applicant Tracking System)** used by recruiters.

---

# ✨ Features

## 🧾 Resume Analysis

* Extracts text from PDF resumes
* Identifies skills, experience, and sections
* Scores based on ATS rules

## 🎯 Job Matching

* Semantic similarity matching
* Skill gap analysis
* Match percentage calculation

## 🤖 AI Resume Enhancement

* GPT-based resume rewriting
* Section-wise improvement suggestions

## 📊 Advanced Reports

* ATS Score Report
* Resume vs Job Comparison
* Insights & Recommendations
* Export as PDF / DOCX

## 💬 Chatbot Assistant

* Resume-based Q&A
* Career guidance
* Context-aware responses

## 🧠 Skill Intelligence System

* Centralized skill database
* Skill extraction & mapping
* API-based skill services

---

# 🏗️ System Architecture

```
Frontend (HTML Templates)
        ↓
Django Backend
        ↓
-----------------------------------
| Resume Parser (PDF Processing)  |
| Semantic Matching Engine        |
| ATS Scoring Engine             |
| GPT Rewrite Module             |
| Chatbot Engine                 |
| Reports Generator              |
-----------------------------------
        ↓
Database (SQLite / MySQL)
```

---

# 🛠️ Tech Stack

## Backend

* Django (Python)
* Django REST Framework

## AI / ML

* NLP (Text Processing)
* Semantic Similarity
* Custom ATS Scoring
* GPT-based rewriting

## Database

* SQLite (default)
* MySQL (optional)

## File Processing

* PDF parsing libraries

## Deployment

* Docker (chatbot module)
* Compatible with AWS / Render / Vercel

---

# 📁 Project Structure

```
resume_skill_matcher/
│
├── chatbot/                  # AI chatbot system
│   ├── app.py
│   ├── chatbot_engine.py
│   ├── context_builder.py
│   └── document_loader.py
│
├── matcher/                  # Core matching logic
│   ├── ai/
│   │   ├── semantic.py
│   │   ├── section_scoring.py
│   │   └── gpt_rewrite.py
│   │
│   ├── reports/
│   │   ├── ats.py
│   │   ├── comparison.py
│   │   ├── insights.py
│   │   └── docx_report.py
│
├── skills/                   # Skill management system
│   ├── api/
│   ├── management/commands/
│   └── master_skills.py
│
├── templates/                # Frontend UI
│   ├── upload_resume.html
│   ├── result.html
│   └── chatbot_interface.html
│
├── media/                    # Uploaded files
├── db.sqlite3                # Database
└── manage.py
```

---

# ⚙️ Installation Guide

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/resume-skill-matcher.git
cd resume-skill-matcher
```

## 2️⃣ Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

## 4️⃣ Run Migrations

```bash
python manage.py migrate
```

## 5️⃣ Run Server

```bash
python manage.py runserver
```

---

# 🚀 Usage Guide

1. Upload Resume (PDF)
2. Upload Job Description
3. Click "Analyze"
4. View:

   * Match Score
   * Missing Skills
   * ATS Score
   * Suggestions
5. Generate reports or use chatbot

---

# 🧠 Core Modules Explained

## 🔹 Semantic Matching (`semantic.py`)

* Converts text into vector representations
* Calculates similarity between resume and job description

## 🔹 ATS Scoring (`section_scoring.py`)

* Evaluates resume based on:

  * Keywords
  * Structure
  * Sections
  * Formatting

## 🔹 GPT Rewriting (`gpt_rewrite.py`)

* Enhances resume content
* Improves bullet points

## 🔹 Insights Engine (`insights.py`)

* Generates actionable recommendations

---

# 🤖 Chatbot System

Located in `/chatbot`

Features:

* Resume-based Q&A
* Context-aware responses
* Uses predefined knowledge + document context

---

# 📊 Reports Generation

* ATS Score Report
* Resume vs Job Comparison
* Insights Report
* Export formats:

  * PDF
  * DOCX

---

# 🔗 API Endpoints (Skills)

| Endpoint              | Description    |
| --------------------- | -------------- |
| `/api/skills/`        | Get all skills |
| `/api/skills/import/` | Import skills  |

---

# 🗄️ Database Schema

Key Models:

* Resume
* JobDescription
* MatchAnalytics
* ChatSession
* Skills

---

# 🚀 Deployment Guide

## Using Docker (Chatbot)

```bash
cd chatbot
docker build -t chatbot .
docker run -p 5000:5000 chatbot
```

## Production Setup

* Use Gunicorn
* Use Nginx
* Deploy on AWS / Render

---

# 🔮 Future Enhancements

* LLM-based full resume generation
* Interview question generator
* Job recommendation engine
* Real-time ATS optimization
* Chrome Extension for LinkedIn

---

# 👨‍💻 Author

**Sahil Koshti**

* Full Stack Developer
* AI Enthusiast

---

# ⭐ Final Note

This project demonstrates:

* Full-stack development
* AI/NLP integration
* Real-world ATS system simulation
* Production-level architecture

---
