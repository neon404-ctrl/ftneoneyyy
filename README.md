# ⚡ CareerPulse AI - AI Resume & Job Match Agent

A modern, high-performance **AI Resume & Job Match Agent** built with Vanilla JavaScript, HTML5, Internal CSS, and OpenRouter API integration. It evaluates resumes, computes target job role fit, performs semantic job description matching, and provides actionable resume improvement suggestions without fabricating data.

---

## 🌟 Features

### 1. Resume Upload & Comprehensive AI Analysis
- **PDF & TXT Parsing**: Client-side text extraction powered by PDF.js without exposing raw files to third-party file servers.
- **Overall Strength Score /100**: Circular SVG score gauge displaying resume quality.
- **Extracted Skills Matrix**: Categorized technical and soft skills pill badges.
- **Career Highlights**: Education, Experience, Projects, Certifications, and Measurable Achievements.
- **Suitable Job Role Recommendations**: Matching job role cards with Fit Score, why you fit, possessed skills, and missing skills.

### 2. Target Job Role Fit Evaluator
- Input any target job role (e.g. `AI Engineer`, `Senior Frontend Developer`).
- **Role Fit Score & Skill Gap**: Differentiates skills already possessed vs. skills needed.
- **High-Priority Skill Gaps**: Highlights critical missing competencies.
- **Step-by-Step Learning Roadmap**: Phased action plan to master required technologies.
- **Resume Customizations**: Role-specific resume modifications.

### 3. Semantic Job Description (JD) Matcher
- Compares resume text with pasted job descriptions based on **meaning and context** (not keyword counting).
- **Match Breakdown**:
  - Technical Skill Match %
  - Experience Match %
  - Project Match %
  - Keyword Match %
- Categorizes exact matching skills, missing skills, and partial/contextual matches.
- Highlights critical JD requirements and tailored resume improvement suggestions.

### 4. Actionable Resume Improvement Engine
- Practical, factual suggestions:
  - Professional summary enhancements
  - Adding unlisted skills (supported by experience text)
  - Project impact rewrites using quantified metrics
  - ATS keyword alignment
  - Technology highlighting

### 5. Interactive UX & Security
- **Try Demo Mode**: Instant offline pre-calculated analysis with sample Senior Software Engineer resume.
- **Dual API Key Support**: Works via Vercel serverless proxy (`/api/analyze`) OR client-side key entry stored in `localStorage`.
- **Dark / Light Professional SaaS UI**: Glassmorphism cards, progress meters, responsive design.

---

## 🚀 Quickstart & Setup

### Prerequisites
- Modern Web Browser (Chrome, Firefox, Edge, Safari).
- Node.js (Optional, only needed if testing Vercel serverless functions locally with Vercel CLI).

### Local Running

1. Clone or download the repository:
   ```bash
   git clone https://github.com/your-username/ai-resume-job-match-agent.git
   cd ai-resume-job-match-agent
   ```

2. Open `index.html` directly in your browser, or serve it using any simple static HTTP server:
   ```bash
   npx serve .
   ```

3. Click **🚀 Try Demo** in the top navigation bar to test all features instantly without an API key!

---

## 🔑 OpenRouter API Configuration

To run live AI analysis on custom PDF resumes:

### Option A: Enter Key in UI (Browser LocalStorage)
1. Open the app in your browser.
2. Click **⚙️ Settings** in the navbar.
3. Enter your [OpenRouter API Key](https://openrouter.ai/keys) (`sk-or-v1-...`).
4. Select your preferred model (e.g., `google/gemini-2.5-flash:free`, `anthropic/claude-3.5-haiku`, `openai/gpt-4o-mini`).
5. Click **Save Settings**.

### Option B: Vercel Serverless API Proxy (Secure Backend Mode)
When deployed to Vercel, requests to `/api/analyze` utilize the server-side environment variables:
- `OPENROUTER_API_KEY`: Your OpenRouter API Key.
- `OPENROUTER_MODEL`: Selected model identifier (defaults to `google/gemini-2.5-flash:free`).

---

## 📦 GitHub Upload Guide

1. Initialize git and commit files:
   ```bash
   git init
   git add .
   git commit -m "Initial commit of AI Resume & Job Match Agent"
   ```

2. Push to GitHub:
   ```bash
   git branch -M main
   git remote add origin https://github.com/your-username/ai-resume-job-match-agent.git
   git push -u origin main
   ```

> ⚠️ **Security Warning**: Ensure `.env` is listed in `.gitignore` and NEVER commit real API keys to GitHub.

---

## 🌐 Vercel Deployment Guide

1. Log in to [Vercel](https://vercel.com).
2. Click **Add New Project** and import your GitHub repository.
3. In the project setup panel:
   - Framework Preset: **Other**
   - Root Directory: `./`
4. Expand **Environment Variables** and add:
   - `OPENROUTER_API_KEY` = `your_openrouter_api_key_here`
   - `OPENROUTER_MODEL` = `google/gemini-2.5-flash:free`
5. Click **Deploy**. Vercel will serve `index.html` and deploy the `/api/analyze.js` serverless proxy automatically!

---

## 🛡️ License & Disclaimers

This project is built for educational and career assistance purposes. AI evaluations and recommendations should be reviewed by the candidate. The system never guarantees employment or interview success.
