# AI Script Writer & Guardrail Studio — Architecture & Requirements Blueprint

*A comprehensive guide on how to architect, specify, and request a production-grade AI script writer that enforces brand consistency, continuity, and strict guardrails for YouTube, Video, and Podcast content.*

---

## 1. Why Standard AI Script Writing Fails (And How Guardrails Fix It)

When content creators ask standard LLMs (ChatGPT, Claude, Gemini) to write a script, three critical problems consistently occur:

1. **Context & Tone Drift:** The AI forgets the creator's signature voice, pacing, and vocabulary midway through the script, defaulting to generic AI phrasing ("In today's fast-paced digital landscape...").
2. **Rule & Sponsor Ignorance:** Crucial requirements—such as sponsor talking points, mandatory disclaimers, or "never say X" brand safety rules—get overlooked or buried.
3. **Structural Pacing Breakdown:** Without segment-level constraints, scripts suffer from bloated introductions, weak hooks, and uncalibrated runtimes.

### The Solution: A Guardrail-First Context Engine
An effective AI Script Writer is not just a text editor—it is a **state-driven context manager** that wraps every AI generation request in a strict hierarchy of rules:

```
+-----------------------------------------------------------------------+
|                    1. GLOBAL BRAND & LORE BIBLE                      |
|  (Tone of Voice, Target Audience, Pronunciation, Recurring Vocabulary)|
+-----------------------------------------------------------------------+
                                   ↓
+-----------------------------------------------------------------------+
|                   2. HARD GUARDRAILS & COMPLIANCE                     |
|      (Must-Include Sponsor Rules, Must-Avoid Words/Competitors)       |
+-----------------------------------------------------------------------+
                                   ↓
+-----------------------------------------------------------------------+
|                   3. SEGMENT-LEVEL BEAT STRUCTURE                     |
|      (Hook 0-30s -> Intro -> Content Beat 1 -> Sponsor -> CTA)        |
+-----------------------------------------------------------------------+
                                   ↓
+-----------------------------------------------------------------------+
|                     4. CONTEXT-AWARE AI INFERENCE                     |
|         (Targeted Rewrites, Guardrail Linters, Hook Generators)       |
+-----------------------------------------------------------------------+
```

---

## 2. What to Ask For: Product Requirements Document (PRD)

When building or commissioning an AI Script Guardrail application, use this exact checklist of features and specifications to define what you need:

### Module A: Brand Bible & Guardrail Engine
* **Tone & Persona Profile:** Stored attributes defining energy level, humor style, technical depth, and pacing (words per minute).
* **Must-Include Checklist (Positive Constraints):** Mandatory items for every project (e.g., CTA to subscribe, sponsor talking points, brand sign-off).
* **Must-Avoid List (Negative Constraints):** Banned vocabulary, competitor mentions, clickbait phrases, or legally restricted claims.
* **Custom Glossary & Lore:** Pronunciation guides, acronym definitions, and show-specific references.

### Module B: Segment-Based Script Editor
* **Time-Mapped Beats:** Scripts must be broken down into discrete segments (*Hook, Intro, Core Point, Sponsor Read, Outro*) rather than a single monolithic block of text.
* **Dual-Column Format:** Separate spoken dialogue/narration from visual cues, B-roll, on-screen text (lower thirds), and sound effects (SFX).
* **Real-Time Pacing Metrics:** Live word count and duration estimation based on the creator's natural WPM rate (defaulting to ~150 WPM).

### Module C: Active Continuity Linter & Rule Checker
* **Automated Guardrail Audit:** A linting engine that scans script text against the Brand Bible and Must-Include/Must-Avoid rules.
* **Tone Drift Score:** Detects phrases that sound robotic, passive, or off-brand and suggests creator-aligned alternatives.
* **Sponsor Compliance Validator:** Ensures sponsor reads hit every contractual key message without exceeding allocated time.

### Module D: Multi-Modal AI Integration & Export (MVP Edition)
* **Zero-Login / Zero-Paywall MVP Engine:** Built-in heuristic and local prompt generator that runs instantly without requiring API keys, user authentication, or subscriptions.
* **System Prompt Exporter:** One-click generation of a self-contained "System Prompt & Context Pack" that can be copied into external AI tools (ChatGPT, Claude, Cursor) while retaining full guardrails.
* **Teleprompter & Production Exports:** Export scripts as clean Markdown, teleprompter-ready plain text, or full production tables.

---

## 3. How to Ask an AI to Build or Extend This App

If you want an AI coding assistant to build or customize this tool for you, use this proven prompt template:

> **Prompt Template for Developers / AI Code Generators:**
> *"I need a web application for YouTube and Podcast scriptwriting that acts as an AI Project Guardrail Studio. The app must separate the writing process into structured, time-mapped segments (Hook, Intro, Core Content, Sponsor, CTA) with separate columns for Spoken Audio and Visual/B-Roll cues. 
> 
> It must include a 'Brand Bible & Guardrails Manager' where I can define:
> 1. Brand Voice & Tone rules
> 2. Hard 'Must-Include' and 'Must-Avoid' constraints
> 3. Sponsor requirements
> 
> The app must feature an 'AI Guardrail Linter' that checks my script against these rules and alerts me to violations or tone drift. It should allow me to connect an OpenAI or Anthropic API key to generate hooks, rewrite segments, and audit scripts with my guardrails automatically injected into the system prompt. Finally, include an 'Export System Prompt' tool so I can copy my complete project context and guardrails into ChatGPT or Claude."*

---

## 4. The Universal AI Guardrail System Prompt Blueprint

When exporting context or calling an LLM API, the application uses this structured system prompt to ensure the AI never violates project rules:

```markdown
# YOU ARE A SENIOR CONTENT WRITING PARTNER & GUARDRAIL ENFORCER
Your job is to assist in writing, editing, and auditing scripts for YouTube, Video, and Podcasts while strictly adhering to the creator's Brand Bible and Hard Guardrails.

## 1. CREATOR BRAND BIBLE
- **Creator Persona & Voice:** {tone_of_voice}
- **Target Audience:** {target_audience}
- **Target Pacing:** {pacing_wpm} words per minute ({pacing_style})
- **Key Glossary & Terms:** {glossary}

## 2. STRICT GUARDRAIL COMPLIANCE (NON-NEGOTIABLE)
### [✓] MUST INCLUDE / REQUIRED ELEMENTS:
{must_include_rules}

### [✗] MUST AVOID / BANNED ELEMENTS:
{must_avoid_rules}

## 3. PROJECT & SPONSOR CONTEXT
- **Project Title:** {project_title}
- **Core Hook / Premise:** {premise}
- **Sponsor Key Messages:** {sponsor_points}

## 4. EXECUTION INSTRUCTIONS
1. When generating or rewriting script segments, always output clean spoken dialogue accompanied by relevant visual/B-roll cues in brackets [Visual: ...].
2. Never use cliché AI filler ("Delve into", "In today's fast-paced world", "Without further ado").
3. Ensure every word aligns with the established Tone of Voice and respects all Must-Avoid rules.
```

---

## 5. Overview of Your Interactive Application

We have built **TrackLine AI — Content Script & Guardrail Studio** (`/home/user/index.html`) as a complete, fully functional implementation of this architecture. It includes:
* **Interactive Guardrail Bible:** Define your Tone, Must-Include/Avoid rules, and Sponsor talking points.
* **Segment-Based Studio:** Drag-and-drop / editable script segments with real-time WPM duration timers and audio/visual separation.
* **Built-in Guardrail Linter:** Automatically scan your script for banned words, missing sponsor points, or AI filler phrases.
* **Live AI + Smart Demo Mode:** Use your own OpenAI/Anthropic API key, or test instantly with the built-in Intelligent Demo AI engine.
* **Prompt & Script Exporter:** Export scripts to Teleprompter format, Markdown, or copy a full System Prompt Context Pack.
