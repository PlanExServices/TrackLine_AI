# TrackLine AI — Video & Podcast Script Guardrail Studio

<p align="center">
  <strong>The Anti-Blank-Page, Anti-Tone-Drift Script Studio for Serious Creators & Teams</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-MVP_v3.5-00b6d4?style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/AI-OpenAI_%7C_Anthropic_BYOK-10b981?style=flat-square" alt="AI Providers">
  <img src="https://img.shields.io/badge/Templates-50_Categorized-f59e0b?style=flat-square" alt="50 Templates">
  <img src="https://img.shields.io/badge/License-MIT-f43f5e?style=flat-square" alt="License">
</p>

---

## 📌 Overview

**TrackLine AI** is a zero-login, local-first **AI Video & Podcast Script Guardrail Studio**. It bridges the gap between creative scriptwriting and AI prompt engineering by treating video production as an integrated, rule-governed system rather than a flat Word document.

### Why Standard AI Scripting Fails
Standard AI tools (*"Let AI write your entire script in 1 click"*) suffer from three fatal flaws:
1. **Tone Drift:** As scripts get longer, LLMs default to generic robotic phrasing (*"In today's fast-paced digital landscape..."*).
2. **Monolithic Bloat:** Asking for a full script at once produces 15-second introductions that cause 40%+ audience drop-offs.
3. **Rule Ignorance:** Contractual sponsor requirements, FTC disclosures, and brand safety rules get ignored.

### How TrackLine AI Solves It
TrackLine AI combines **time-mapped dual-column beats**, **strict positive/negative brand guardrails**, and **prompt portability** into a fast, browser-based studio that runs instantly offline or connects to live OpenAI (`gpt-4o`) and Anthropic (`claude-3-5-sonnet`) APIs.

---

## 🔥 Key Superpowers & Capabilities

| Capability | Description |
| :--- | :--- |
| **1. Time-Mapped Beats** | Breaks scripts into modular beats (`Hook`, `Intro`, `Content`, `Sponsor`, `CTA`), preventing rambling intros. |
| **2. Dual-Column Copy** | Separates **Spoken Narration** from **Visual/B-Roll & SFX Cues** (`[Visual: ...]`) so editors stay aligned. |
| **3. Hook A / Hook B Testing** | Script and toggle between **Hook A** and **Hook B** on Beat 1 to test two opening angles without duplicating scripts. |
| **4. Live WPM Math & Stopwatch** | Adjust target WPM (`120–190`) to recalculate speaking duration live. Use the built-in **`⏱️ Test Pace`** stopwatch to time your actual reading speed. |
| **5. Brand Guardrail Engine** | Enforces your signature tone, required Must-Include rules, and banned Must-Avoid words across every beat. |
| **6. 0–100 Retention Scorecard** | Automated linter scores your script (`0–100`) based on hook length (<60 words), 0 AI clichés, and visual B-roll frequency. |
| **7. FTC Sponsor Ad Audit** | Automatically audits sponsor beats for mandatory legal disclosure terms (*"Sponsored by"*, *"Ad"*, *"Brought to you by"*). |
| **8. Live OpenAI & Claude BYOK** | Connect your own OpenAI (`gpt-4o`) or Anthropic (`claude-3-5-sonnet`) API key for dynamically reasoned AI co-writing. |
| **9. 1-Click Platform Repurposing** | Instantly transform a script into a 60s viral TikTok short (`165 WPM`), a 75s LinkedIn executive take (`150 WPM`), or a 30s podcast ad (`145 WPM`). |
| **10. 50 Categorized Templates** | Prebuilt structural outlines across 10 industry categories (YouTube, TikTok, Podcasts, B2B SaaS, E-Commerce UGC, Edu, Games, Webinars, News, Corporate). |
| **11. Writer's Block Nudge Studio** | Interactive rescue studio with 5 Hook Formulas, 4 Middle-Beat Sag fixes, 4 Seamless CTA endings, and 10 Plug-and-Play B-Roll cues. |
| **12. Fullscreen Teleprompter** | High-contrast `#000` black reader with **Spacebar Auto-Scroll**, adjustable typography, and **Mirror Mode** for physical glass rigs. |
| **13. Official 45s Promo Player** | Interactive video player (`trackline_promo_video.html`) with real AI `.jpg` storyboard stills, voiceover MP3, and 3-mode preview tabs. |
| **14. File Import & PDF Export** | Import existing `.txt`/`.md` script files, copy System Prompt packs for ChatGPT/Claude, or **Save as PDF** to print a white-background Agency Storyboard Table. |

---

## 🚀 Quick Start & Installation

### Option A: Open Locally in Your Browser (Zero Setup)
1. Download or clone this repository:
   ```bash
   git clone https://github.com/your-username/trackline-ai.git
   cd trackline-ai
   ```
2. Double-click `index.html` to open it in any modern browser (Chrome, Firefox, Safari, Edge).
3. Everything runs locally in your browser with zero server required!

### Option B: Deploy to GitHub Pages (Free Hosting)
1. Fork this repository on GitHub.
2. Go to your repository **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** and choose `main` / `/ (root)`.
4. Your TrackLine AI Studio is now live and accessible from anywhere!

---

## 📂 Repository File Structure

```
trackline-ai/
├── index.html                           # Main TrackLine AI Guided Studio App (MVP v3.5)
├── trackline_promo_video.html           # Official 45-Second Interactive Marketing Clip Player
├── trackline_marketing_clip.mp3         # Spoken-word voiceover narration audio asset
├── storyboard_beat1.jpg                 # AI 16:9 cinematic storyboard frame (Beat 1: Hook)
├── storyboard_beat2.jpg                 # AI 16:9 cinematic storyboard frame (Beat 2: Guardrails)
├── storyboard_beat3.jpg                 # AI 16:9 cinematic storyboard frame (Beat 3: CTA)
├── README.md                            # Official GitHub project documentation
├── LICENSE                              # Open-source MIT License
├── AI_Script_Writer_Blueprint.md        # Architecture PRD & Guardrail-First Context blueprint
├── Mega_50_Script_Template_Library.md   # Written reference guide for all 50 templates & nudges
├── Master_Prompt_Templates_Library.md   # Prompt engineering reference & "VideoNL" audit
└── run_verification_suite.py            # 5-point automated Node.js syntax & event-handler CI/CD test suite
```

---

## 🧪 Running Automated Verification (CI/CD)

TrackLine AI includes an automated verification script that audits JS syntax, HTML event-handler mappings, DOM ID integrity, WPM math helpers, and XSS sanitization across the codebase:

```bash
python3 run_verification_suite.py
```
*Requires Python 3, `beautifulsoup4`, and Node.js installed.*

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
