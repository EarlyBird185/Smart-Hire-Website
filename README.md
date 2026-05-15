# SmartHire 🎯
### AI-Powered Resume Screening & Career Intelligence Platform

> Upload your CV, let AI extract your skills, hunt live job opportunities, and reach out to companies — all in one intelligent workflow.

🌐 **Live Demo:** [smarthire-app.netlify.app](https://smarthire-app.netlify.app)

---

## 📌 Overview

SmartHire is a client-side Single Page Application (SPA) that automates the end-to-end job application process. It scans uploaded CVs using AI, matches candidates with live job opportunities, generates application roadmaps, and sends personalised outreach emails — all from the browser.

---

## ✨ Features

- **5-Step Applicant Wizard** — Profile → Documents → CV Scan → Job Matches → Email Outreach
- **AI CV Scanner** — Extracts technical skills, soft skills, qualifications, and job-fit keywords
- **Real-Time Job Matching** — Surfaces actively hiring companies ranked by match score
- **Application Roadmap Generator** — Step-by-step guide per company
- **AI Email Outreach** — Drafts and sends personalised emails with CV attached via Claude AI API
- **Drag & Drop File Upload** — PDF/DOCX CV and official certificate ingestion
- **Response Tracking** — Notifies applicant when companies respond
- **Fully Responsive** — Mobile-first design with CSS Grid and Flexbox

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| Styling | CSS Custom Properties, CSS Grid, Flexbox, Keyframe Animations |
| File Handling | HTML5 File API, FileReader, Drag & Drop API |
| AI Integration | Claude AI REST API (Anthropic) via `fetch()` / `async-await` |
| State Management | Vanilla JS Object-based State Pattern |
| Deployment | Netlify CDN with HTTPS/TLS (Let's Encrypt) |
| Architecture | Single Page Application (SPA), Event-Driven UI |

---

## 🚀 Getting Started

### Option 1 — Open Directly
Just open `index.html` in any modern browser. No build step required.

```bash
git clone https://github.com/laibafatima4891/smarthire.git
cd smarthire
open index.html
```

### Option 2 — Deploy to Netlify
1. Go to [netlify.com/drop](https://netlify.com/drop)
2. Drag and drop the `index.html` file
3. Get a live HTTPS URL instantly

---

## 📁 Project Structure

```
smarthire/
├── index.html        # Complete SPA — HTML, CSS, and JS in one file
├── README.md         # Project documentation
├── LICENSE           # MIT License
└── .gitignore        # Git ignore rules
```

---

## 🔑 API Configuration

This project uses the **Anthropic Claude AI API** for email generation.

To use your own API key:
1. Get a key from [console.anthropic.com](https://console.anthropic.com)
2. Replace the API key in the fetch call inside `index.html`

> ⚠️ Never expose API keys in client-side code in production. Use a backend proxy or environment variables.

---

## 📸 Screenshots

| Landing Page | CV Scan | Job Matches |
|---|---|---|
| Trust-optimised hero section | Animated AI scan pipeline | Ranked company cards |

---

## 👩‍💻 Author

**Laiba Fatima**
- GitHub: [@laibafatima4891](https://github.com/laibafatima4891)
- Email: laibafatima4891@gmail.com
- Netlify: [Smart Hire Team](https://app.netlify.com/teams/laibafatima4891)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
