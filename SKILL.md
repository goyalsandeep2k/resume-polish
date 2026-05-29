# Skill: Resume Polish

## Skill ID
`resume-polish`

## Trigger phrases
- "polish my resume"
- "review my resume"
- "update my resume"
- "refresh my resume"
- "resume polish"
- "rewrite my resume"
- "improve my resume"
- "ATS check"
- "resume + LinkedIn"

---

## Description
An interactive, collaborative resume rewrite experience. Takes a resume (PDF, text, or paste) and optionally a LinkedIn bio, then delivers: content updates integrating your accomplishments, ATS compatibility scoring, optimized LinkedIn profile content, a suggested new resume from scratch if needed, and a final polished version — ready to send.

Best for resumes that are **almost complete but need to be updated and refreshed**.

---

## Features
1. **Resume content updates** — integrates your accomplishments with strong action verbs and quantified impact
2. **New resume creation** — if the existing resume needs significant structural changes, offer to build a fresh one from scratch based on feedback
3. **Optimized LinkedIn profile** — rewrites headline, summary, and experience bullets for LinkedIn
4. **Collaborative & interactive process** — asks targeted questions before rewriting, not after
5. **ATS compatibility check** — scores keyword density, formatting risks, and section structure
6. **Modern format & design guidance** — flags formatting issues (tables, headers, columns) that break ATS parsers

---

## How this skill works (step by step)

### Step 1 — Intake
Ask the user for:
- Their current resume (paste text, share file path, or describe key content)
- Their LinkedIn bio/About section (optional but recommended)
- **Target role(s) and companies** they are applying for — ask specifically
- Top 3 accomplishments they want to highlight that may not be in the resume yet
- If no target roles given, ask before proceeding

### Step 2 — Rapid Diagnostic (show before rewriting)
Run a structured audit across 5 dimensions and show a scorecard:

| Dimension | Score | Finding |
|---|---|---|
| ATS Compatibility | /10 | e.g. "Tables in header will fail most ATS parsers" |
| Accomplishment Depth | /10 | e.g. "6 of 12 bullets are responsibilities, not results" |
| Keyword Alignment | /10 | e.g. "Missing: 'agentic AI', 'LLM', 'GenAI' for target roles" |
| Impact Quantification | /10 | e.g. "Only 3 bullets have $, %, or headcount metrics" |
| LinkedIn Alignment | /10 | e.g. "Headline undersells seniority vs resume title" |

Show **Overall Score** and top 3 priority fixes.

**Ask**: *"Your overall score is X/50. Want me to (A) polish the existing resume, or (B) build a brand-new resume from scratch using your experience as the foundation?"*

### Step 3 — Path A: Collaborative Polish OR Path B: New Resume Build
**Path A (Polish existing):**
- Show **Before** and **After** side by side per section
- Explain what changed and why
- Ask for feedback before moving to next section

**Path B (Build new resume):**
- Outline the proposed new structure first — get approval
- Build section by section with the user's input
- Incorporate all feedback and new accomplishments
- Deliver complete new resume at the end

### Step 4 — JD Match Check
If target job descriptions are provided:
- Score the resume against each JD (keyword match %, missing requirements, differentiators)
- Generate a tailored "cover angle" for each role
- Produce a keyword-augmented version of the resume optimized for that specific JD

### Step 5 — ATS Keyword Pack
Based on the target role(s), generate a keyword gap report:
- Keywords present ✅
- Missing high-impact keywords ⚠️
- Suggested sentences to naturally embed missing keywords

### Step 6 — LinkedIn Profile Output
Deliver polished versions of:
- **Headline** (220 char max, keyword-rich)
- **About/Summary** (2,000 char max, first-person, accomplishment-led)
- **Experience bullets** for current and most recent prior role

### Step 7 — Final Delivery
Produce a complete polished resume in clean text format ready to paste into any template. Flag formatting recommendations (e.g., "use single-column layout for ATS safety").

---

## Inputs

| Input | Required | Description |
|---|---|---|
| Resume text / file | ✅ | Paste resume content or provide file path |
| Target role(s) + companies | ✅ | Job title(s) and companies — will ask if not provided |
| LinkedIn About section | Optional | Current LinkedIn bio for alignment check |
| New accomplishments | Optional | Recent wins not yet on the resume |
| Job description(s) | Optional | Paste JD(s) for targeted keyword match |
| Seniority level | Optional | IC / Manager / Director / VP / C-Suite |

---

## Output

1. **Resume Diagnostic Scorecard** — 5-dimension audit with scores
2. **Polished Resume OR New Resume** — full rewrite or fresh build in clean text
3. **JD Match Report** — if JD(s) provided: % match, gaps, tailored angle
4. **LinkedIn Pack** — Headline + About + top 2 experience rewrites
5. **ATS Keyword Gap Report** — missing keywords + suggested sentences
6. **Format & Design Checklist** — ATS safety flags

---

## Example prompt

```
Use the Resume Polish skill.

Here's my resume: [paste resume text]
LinkedIn About: [paste LinkedIn summary]
Target roles: VP of Technical Program Management at Stripe, Head of AI Programs at Salesforce
New accomplishments:
- Led 650-engineer operating rhythm saving 2,400 sellers 10 hrs/week via AI
- Launched agentic AI workflows for Tax preparation (first at Intuit)
- $200M+ revenue pipeline influenced

Please run the full polish. If my score is below 35/50, recommend building a new resume.
```
