# Master Prompt Templates & Content System Library
*An architectural evaluation of the "VideoNL" dog-breeds prompt, followed by a curated library of 10 Production-Ready Master Prompt Templates across diverse subjects and platforms.*

---

## PART 1: Architectural Audit & Evaluation of "VideoNL" (The Dog Breeds Master Prompt)

Your provided prompt (`VideoNL`) is an exceptional example of **system-level prompt engineering**. It does not treat an LLM as a passive text generator; instead, it enforces an industrial pipeline (*Research → Scripting → Production → Legal → Distribution → Scaling*). 

### 1. What Makes It Elite (Core Strengths)
* **Role Stacking with Built-in Friction:** Combining a *viral short-form strategist, canine genetics researcher, and digital marketing attorney* forces the AI to navigate competing priorities: engagement vs. scientific accuracy vs. FTC compliance.
* **Granular Time-to-Structure Mapping:** Explicitly segmenting 25–30 second scripts into `[0-3 sec] HOOK`, `[3-8 sec] SETUP`, `[8-20 sec] PAYOFF`, etc., prevents the classic LLM failure mode of 15-second introductions.
* **Algorithmic Loop Design:** Commanding that the "last frame connects to the first" exploits short-form completion-rate mechanics.
* **Escape Hatch / Graceful Degradation:** Instructing the LLM to *"complete Sections 1-3 fully, then summarize 4-6 if truncated"* ensures that even under token pressure, the core deliverables remain intact.

### 2. Three Critical 2026 Blind Spots & How to Harden Them
If you use this prompt structure across different niches in 2026, add these three defensive guardrails to prevent common LLM pitfalls:

1. **The Citation Hallucination Trap (Section 1):**
   * *The Problem:* When asked for "obscure, verifiable citations" in a structured table, LLMs frequently synthesize plausible-sounding journal titles or researcher names.
   * *The Fix:* Add a strict **Negative Verification Guardrail**:
     > *"CRITICAL CITATION RULE: Do not extrapolate or invent citations. If an obscure breed fact cannot be directly attributed to an established veterinary journal or official breed standard (AKC/FCI) in your pre-training data, omit it. Only cite verified real-world journals."*

2. **Word-Count to Second Mismatch (Section 2):**
   * *The Problem:* LLMs cannot accurately judge time in seconds without word-rate constraints. A "12-second payoff" block often gets written with 50+ words (which takes 20+ seconds to read aloud).
   * *The Fix:* Bind time segments to hard word counts:
     > *"Pacing Constraint: Assume an average speaking speed of 2.5 words per second. [0-3 sec] HOOK = max 8 words. [8-20 sec] PAYOFF = strictly 25–30 words max."*

3. **Pinned Comment Velocity Throttling (Section 5):**
   * *The Problem:* In 2026, TikTok and Shorts algorithmic spam classifiers aggressively throttle the reach of videos where the creator immediately pins an external link in the comments within the first 15 minutes.
   * *The Fix:* Update the operational checklist:
     > *"Operational Rule: Post the video cleanly first. Wait 45–60 minutes after initial distribution velocity before pinning the promotional comment."*

---

## PART 2: 10 Master Prompt Templates for Different Subjects & Platforms

Use these structured copy-paste prompt blueprints for your projects. Each follows the same 10-point architecture (Role Stacking, Constraint Clarity, Production Shot Lists, Quality Gates, and Escape Hatches).

---

### TEMPLATE 1: [Shorts / TikTok / Reels] B2B SaaS & AI Workflow Explainer Series
**Target Medium:** 30–45 Second Micro-Tutorials  
**Subject:** B2B Productivity & AI Workflow Automation  

```markdown
You are a senior workflow architect, SaaS growth strategist, and conversion copywriter combined. Your task is to build a complete launch package for a 15-video TikTok/YouTube Shorts series demonstrating counter-intuitive AI workflow hacks, with subtle brand promotion for our SaaS app integrated into end screens.

## CONTEXT & CONSTRAINTS
- Target Audience: Busy product managers, developers, and agency founders.
- Video Duration: Strictly 35-45 seconds (2.5 words/sec read rate = 85-110 words total).
- Core Goal: High saves and shares by revealing specific, non-obvious software workflows.

## DELIVERABLES (in order)
### 1. 15 WORKFLOW HACKS TABLE
Provide 15 specific, actionable workflow automations that solve real bottlenecks.
Table Columns: | # | Hack Title | Target Bottleneck | Why Ordinary Methods Fail | Tool Stack |

### 2. 15 PRODUCTION SCRIPTS
Use this structure for each script:
[0-3 sec | max 8 wds] VISUAL PATTERN INTERRUPT + CONTROVERSIAL CLAIM
[3-10 sec | 15-18 wds] THE COMMON MISTAKE (Why 90% of people waste hours on this)
[10-33 sec | 50 wds] THE EXACT WORKFLOW (Step-by-step screen action)
[33-40 sec | 15 wds] LOOP HOOK + RESOURCE TEASE (Tease next hack in pinned comment)

### 3. ON-SCREEN UI SHOT LIST
For each script, detail: (a) Exact screen recording zoom coordinates, (b) Text overlay popups, (c) SFX cues (clicks, risers, error buzzers).
```

---

### TEMPLATE 2: [YouTube Long-Form] 10-Minute Deep-Dive Tech / Hardware Benchmark Essay
**Target Medium:** 10–12 Minute YouTube Video  
**Subject:** Consumer Tech, Workstations & AI Hardware  

```markdown
You are a hardware systems benchmark analyst, documentary filmmaker, and tech educator. Your task is to architect a 10-minute long-form YouTube video comparing portable laptop workstations versus desktop GPUs for real-world creative workloads.

## CONTEXT & CONSTRAINTS
- Pacing: 150 Words Per Minute (~1,500 words total script).
- Anti-Fluff Guarantee: Never use synthetic benchmarks (Geekbench/Cinebench) without tying them directly to real-world timeline playback or render times.

## DELIVERABLES
### 1. 5-ACT STRUCTURE BEAT SHEET
Detail the 5 core acts with timestamps, word allocations, and audience retention hooks.
Act I: The Hook & Premise (0:00-1:15) | Act II: The Anatomy of a Bottleneck (1:15-3:30) | Act III: Real-World Multi-Cam Stress Test (3:30-6:30) | Act IV: Sponsor Integration & Thermal Reality (6:30-8:30) | Act V: The Purchasing Verdict (8:30-10:00).

### 2. FULL TWO-COLUMN SCRIPT
Provide a complete production script with column 1 for Spoken Narration and column 2 for Visual B-Roll / Overlay Chart cues.

### 3. RETENTION AUDIT CHECKLIST
List 5 specific pattern interrupts (camera angle switches, chart overlays, B-roll zooms) placed at high-dropoff timestamps (1:00, 3:00, 5:30, 7:00).
```

---

### TEMPLATE 3: [Podcast / Vodcast] Narrative Business Breakdown & Sponsor Scripting
**Target Medium:** 45-Minute Video Podcast Episode  
**Subject:** Founder Strategy, Market Economics & Case Studies  

```markdown
You are an investigative business journalist, seasoned podcast host, and broadcast director. Your task is to create an episode dossier and structured script outline for a 45-minute vodcast breaking down how a bootstrapped startup defeated a venture-backed competitor.

## DELIVERABLES
### 1. EPISODE NARRATIVE ARC & TIMESTAMPS
Create an 8-segment episode roadmap: Cold Open Hook -> Title Card -> Core Thesis -> Historical Origin -> The Battle / Pivot -> Sponsor Integration -> The Breakthrough -> Actionable Takeaway.

### 2. HOST SCRIPT & QUESTION TREE
Provide full verbatim spoken dialogue for the Cold Open (60 seconds) and Sponsor Transition (60 seconds), plus a 15-question branching interview tree for guest banter.

### 3. SPONSOR COMPLIANCE & FTC PACK
Draft 3 variations of the sponsor talking points (60s mid-roll, 30s host endorsement, and 15s quick shoutout) ensuring natural flow and FTC disclosure.
```

---

### TEMPLATE 4: [IG Reels / TikTok Ads] UGC E-Commerce Direct Response Ad Framework
**Target Medium:** 20–30 Second Paid / Organic Ad  
**Subject:** Physical Products, Wellness & Lifestyle Brands  

```markdown
You are an e-commerce creative director, consumer psychology researcher, and performance media buyer. Your task is to engineer a 5-ad testing framework for a high-retention UGC (User Generated Content) TikTok/Reel campaign promoting a physical daily wellness product.

## DELIVERABLES
### 1. 5 HOOK & ANGLE MATRIX
Table: | Ad # | Psychological Angle | Visual Hook (First 2s) | Verbal Hook | Target Persona |

### 2. 5 SHORT-FORM AD SCRIPTS (25 SECONDS)
Format:
[0-2s] THE HOOK (Problem agitating visual)
[2-8s] EMPATHY & AGITATION (Why existing solutions failed)
[8-18s] THE MECHANISM / PRODUCT DEMO (Show it working)
[18-25s] PUNCHY OFFER & CTA (Guarantee + clear instruction)

### 3. VISUAL ROE (RULES OF ENGAGEMENT)
Specify lighting style, iPhone camera settings (4K 60fps natural), lower-third caption style, and sound design.
```

---

### TEMPLATE 5: [YouTube Long-Form / Micro-Doc] Historical & Scientific Explainer Series
**Target Medium:** 8–10 Minute Educational Micro-Documentary  
**Subject:** History of Technology, Economics, or Astronomy  

```markdown
You are an award-winning science communicator, archival historian, and documentary screenwriter. Build a complete production blueprint for an 8-minute YouTube educational video exploring a forgotten historical invention that shaped modern computing.

## DELIVERABLES
### 1. ARCHIVAL EVIDENCE & SOURCE BIBLE
Provide 5 verified historical primary sources, patents, or academic papers that anchor the script.

### 2. TIMELINED STORY BEATS
Map out the suspense arc using a 4-chapter documentary format. Ensure each chapter ends with a curiosity loop before transitioning.

### 3. FULL TWO-COLUMN NARRATION & VISUAL CUES
Write the complete script. Include instructions for archival photo pan-and-scan (Ken Burns effect), animated infographic diagrams, and musical tone shifts.
```

---

### TEMPLATE 6: [Interactive Video Game] RPG Quest Dialogue & Branching Lore Script
**Target Medium:** Interactive Game Narrative / Quest Dialogue Engine  
**Subject:** Fantasy / Sci-Fi RPG NPC Branching Dialogue  

```markdown
You are a lead game writer, narrative designer, and lore worldbuilder. Build an interactive quest dialogue script for an NPC encounter in a dark sci-fi RPG where the player must decide whether to expose a corporate conspiracy.

## DELIVERABLES
### 1. NPC PROFILE & SPEECH GUARDRAILS
Define the NPC's background, speaking cadence, vocabulary prohibitions, and emotional triggers.

### 2. BRANCHING DIALOGUE TREE (JSON + HUMAN READABLE)
Create a dialogue tree with 3 distinct player choices (Aggressive / Empathetic / Analytical). Show NPC responses, skill check requirements, and quest state flags.

### 3. LORE CONTINUITY LINTER
Provide a 5-rule checklist ensuring the dialogue never contradicts core worldbuilding canons or timeline events.
```

---

### TEMPLATE 7: [LinkedIn / X Video] Executive Thought Leadership & Market Take
**Target Medium:** 60–90 Second Professional Video  
**Subject:** B2B Enterprise AI Strategy & Market Shifts  

```markdown
You are an enterprise CTO, B2B executive speechwriter, and LinkedIn organic growth strategist. Write a 75-second direct-to-camera thought leadership script on why enterprise AI pilots fail at deployment.

## DELIVERABLES
### 1. THE CONTROVERSIAL THESIS
State the 1-sentence contrarian industry truth that challenges conventional C-suite wisdom.

### 2. THE 75-SECOND SCRIPT (TWO-COLUMN)
[0-5s] PATTERN INTERRUPT HOOK (Direct executive challenge)
[5-25s] THE $10M MISTAKE (Real data on why pilots stall)
[25-60s] THE 3-STEP CORRECTION (Actionable strategic framework)
[60-75s] CONVERSATION CTA (Invite debate in comments)

### 3. EXECUTIVE PRESENCE SHOT LIST
Specify camera framing, subtle graphic slide-ins, and professional subtitle formatting.
```

---

### TEMPLATE 8: [TikTok / Shorts] Personal Finance & Wealth Building Micro-Lesson
**Target Medium:** 30-Second Explainer  
**Subject:** Financial Literacy, Index Funds, & Tax Optimization  

```markdown
You are a CERTIFIED FINANCIAL PLANNER™, fintech educator, and viral content strategist. Create a 30-second TikTok script explaining a legal tax-advantaged account strategy in simple, high-retention terms.

## DELIVERABLES
### 1. COMPLIANCE & DISCLAIMER SHIELD
Provide the exact verbal and on-screen educational disclaimer required to prevent financial advice liability.

### 2. 30-SECOND FAST-PACED SCRIPT
[0-3s] HOOK: Visual calculation shock
[3-12s] THE STANDARD WAY (What most taxpayers lose)
[12-25s] THE OPTIMIZED RULE (How the rule works with real numbers)
[25-30s] SUMMARY & TAKEAWAY

### 3. ON-SCREEN CALCULATION OVERLAY TIMING
Detail exactly which math figures appear on screen and when they should highlight.
```

---

### TEMPLATE 9: [Webinar / Live Stream] 45-Minute High-Converting Presentation Script
**Target Medium:** Structured Video Presentation  
**Subject:** Software Demo, Masterclass, or Coaching Challenge  

```markdown
You are a master webinar sales engineer, instructional designer, and live presentation host. Build a 45-minute presentation script and slide deck outline for a webinar teaching agency owners how to automate client onboarding.

## DELIVERABLES
### 1. THE 5-STAGE WEBINAR ARC
1. Introduction & Authority Proof (10 mins) -> 2. The Paradigm Shift (10 mins) -> 3. The Live Framework Demo (15 mins) -> 4. The Offer & Case Studies (5 mins) -> 5. Live Q&A & Scarcity (5 mins).

### 2. CRITICAL TRANSITION SCRIPTS
Write the exact word-for-word spoken transition from the educational content into the offer presentation to prevent audience drop-off.

### 3. SLIDE-BY-SLIDE VISUAL PROMPT LIST
Describe the visual layout for the 15 most important slides (diagrams, bullet reduction, proof screenshots).
```

---

### TEMPLATE 10: [Newsletter / Video Hybrid] Weekly Industry News & Commentary Digest
**Target Medium:** Substack / YouTube Weekly Digest  
**Subject:** AI Trends, Tech Policy, or Market Weekly Recap  

```markdown
You are an industry analyst, newsletter editor-in-chief, and video commentator. Architect a hybrid weekly digest package that includes a 3-minute video summary script and an accompanying 1,000-word structured newsletter breakdown.

## DELIVERABLES
### 1. THE TOP 3 STORIES SCORECARD
Provide a table ranking the week's top 3 developments by: Strategic Impact Score (1-10), Who Wins, Who Loses, and The 1-Sentence Executive Summary.

### 2. 3-MINUTE VIDEO RECAP SCRIPT
Write a punchy, high-tempo 450-word script covering the 3 stories with lower-third headline cues.

### 3. NEWSLETTER DEEP-DIVE SECTIONS
Outline the companion written sections with bulleted takeaways and citation links.
```

---

## PART 3: How These Templates Work in Your MVP Studio (`index.html`)

We have integrated 7 of these core subject categories directly into your interactive **MVP Studio Application** (`/home/user/index.html`). 

When you open the app and click **Templates**, you can now instantly load:
1. **10-Minute Deep Dive YouTube Tech Review** *(Hardware & SaaS)*
2. **60-Second Viral TikTok / Short** *(Rapid Value & Hooks)*
3. **Sponsored Podcast Episode Segment** *(B2B / Conversational)*
4. **B2B SaaS 45-Second Demo Explainer** *(Productivity / Workflow)*
5. **E-Commerce UGC Direct Response Ad** *(Physical Product / D2C)*
6. **Educational Micro-Documentary Beat Sheet** *(History & Science)*
7. **Interactive RPG Quest & NPC Dialogue Tree** *(Video Game Narrative)*

Every template pre-loads both Spoken Narration and Visual/B-Roll Cues, configures the WPM slider, and populates the appropriate Must-Include and Must-Avoid guardrail rules so you can start writing and linting immediately.
