# Skill: Resume Polish

## Skill ID
`resume-polish`

## Trigger phrases
Use this skill when the user says any of:
- "polish my resume"
- "review my resume"
- "is my resume good enough"
- "resume polish"
- "check my resume"
- "update my resume"
- "refresh my resume"
- "ATS check"
- "resume + LinkedIn"

---

## Description
An interactive, collaborative resume review and polish experience. Takes a resume (PDF, text, or paste) and optionally a LinkedIn bio, then delivers: content updates integrating your accomplishments, ATS compatibility scoring, optimized LinkedIn profile content, and a final polished version — ready to send.

Best for resumes that are **almost complete but need to be updated and refreshed**.

---

## Features
1. **Resume content updates** — integrates your accomplishments with strong action verbs and quantified impact
2. **Optimized LinkedIn profile** — rewrites headline, summary, and experience bullets for LinkedIn
3. **Collaborative & interactive process** — asks targeted questions before rewriting, not after
4. **ATS compatibility check** — scores keyword density, formatting risks, and section structure
5. **Modern format & design guidance** — flags formatting issues (tables, headers, columns) that break ATS parsers

---

## How this skill works (step by step)

### Step 1 — Intake
Ask the user for:
- Their current resume (paste text, share file path, or describe key content)
- Their LinkedIn bio/About section (optional but recommended)
- Target role(s) they are applying for
- Top 3 accomplishments they want to highlight that may not be in the resume yet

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

Ask: *"Want me to fix all of these, or focus on specific sections first?"*

### Step 3 — Collaborative Rewrite
For each section (Summary → Experience → Skills → LinkedIn):
- Show **Before** and **After** side by side
- Explain what changed and why
- Ask for feedback before moving to the next section
- Incorporate any new accomplishments the user provides mid-session

### Step 4 — ATS Keyword Pack
Based on the target role(s), generate a keyword gap report:
- Keywords present ✅
- Missing high-impact keywords ⚠️
- Suggested sentences to naturally embed missing keywords

### Step 5 — LinkedIn Profile Output
Deliver polished versions of:
- **Headline** (220 char max, keyword-rich)
- **About/Summary** (2,000 char max, first-person, accomplishment-led)
- **Experience bullets** for current and most recent prior role

### Step 6 — Final Delivery
Produce a complete polished resume in clean text format, ready to paste into any template. Flag any formatting recommendations (e.g., "use single-column layout for ATS safety").

---

## Inputs

| Input | Required | Description |
|---|---|---|
| Resume text / file | ✅ | Paste resume content or provide file path |
| LinkedIn About section | Optional | Current LinkedIn bio for alignment check |
| Target role(s) | ✅ | Job title(s) you're applying for |
| New accomplishments | Optional | Recent wins not yet on the resume |
| Seniority level | Optional | IC / Manager / Director / VP / C-Suite |

---

## Output

1. **Resume Diagnostic Scorecard** — 5-dimension audit with scores
2. **Polished Resume** — Full rewrite in clean text
3. **LinkedIn Pack** — Headline + About + top 2 experience rewrites
4. **ATS Keyword Gap Report** — Missing keywords + suggested sentences
5. **Format & Design Checklist** — ATS safety flags

---

## Example prompt

```
Use the Resume Polish skill.

Here's my resume:
[paste resume text]

LinkedIn About:
[paste LinkedIn summary]

Target roles: VP of Technical Program Management, Head of AI Programs
New accomplishments to add:
- Led 650-engineer operating rhythm saving 2,400 sellers 10 hrs/week via AI
- Launched agentic AI workflows for Tax preparation (first at Intuit)
- $200M+ revenue pipeline influenced across GTM transformation programs

Please run the full polish including ATS check and LinkedIn optimization.
```

---

## Tips for best results
- The more accomplishments you share (even rough notes), the stronger the output
- Provide 2–3 target job descriptions if possible — dramatically improves keyword alignment
- For LinkedIn, share your current headline so the rewrite retains your personal voice
- If you have a specific ATS system to target (Workday, Greenhouse, Lever), mention it
