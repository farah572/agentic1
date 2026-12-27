## System Prompt Observations

### Test A (Everything in one message — 3 runs)
- **Run 1:** 
Candidate Summary: Alice Martin

Mid-level marketing professional with 5 years of experience and a practical blend of organic acquisition, content creation, and execution. Her profile fits roles that need someone to own campaigns end-to-end—from planning and drafting to search visibility—without heavy hand-holding.

    Experience: 5 years in marketing (mid-level)

    Core Strengths: SEO, copywriting, project management

    Best-Fit Roles: Content Marketing Manager, Growth/Inbound Marketer, Digital Marketing Specialist, Marketing Project Lead

Suggested Screening Focus

    SEO & Copywriting: Ask for concrete examples of traffic/ranking gains and how she balances search intent with brand voice.

    Project Management: Probe her stack (e.g., Jira, Asana, Notion), cross-functional coordination with design/dev, and how she handles competing deadlines.

    Gaps to Clarify: Paid media, analytics/attribution tooling, budget ownership, and industry/B2B vs. B2C context.

- **Run 2:** 
Candidate Summary: Alice Martin

Mid-level marketing professional with 5 years of experience and a practical blend of organic acquisition, content creation, and execution. Her profile fits roles that need someone to own campaigns end-to-end—from planning and drafting to search visibility—without heavy hand-holding.

    Experience: 5 years in marketing (mid-level)

    Core Strengths: SEO, copywriting, project management

    Best-Fit Roles: Content Marketing Manager, Growth/Inbound Marketer, Digital Marketing Specialist, Marketing Project Lead

Suggested Screening Focus

    SEO & Copywriting: Ask for concrete examples of traffic/ranking gains and how she balances search intent with brand voice.

    Project Management: Probe her stack (e.g., Jira, Asana, Notion), cross-functional coordination with design/dev, and how she handles competing deadlines.

    Gaps to Clarify: Paid media, analytics/attribution tooling, budget ownership, and industry/B2B vs. B2C context.
- **Run 3:** 
Candidate Summary: Alice Martin

Mid-level marketer with 5 years of experience spanning search visibility, messaging, and delivery coordination. Strong fit for lean or fast-moving teams that need a generalist who can scope content initiatives, draft copy, and keep launches on schedule.

    Experience: 5 years in marketing (mid-level)

    Core Skills: SEO, copywriting, project management

    Potential Fit: Content Marketing Manager, Inbound/SEO Marketer, Marketing Operations/Project Coordinator

Recruiter Screen Priorities

    Results & Craft: Request portfolio samples tied to rankings, organic traffic, lead quality, or engagement.

    Workflow & Ownership: Clarify how she scopes briefs, manages timelines with stakeholders, and handles revisions.

    Unknowns to Verify: Tooling (SEO suites, CMS, PM software), B2B vs. B2C focus, paid media exposure, and budget/reporting responsibilities.
    
### Test B (System prompt first, then user message — 3 runs)

- **Run 1:**
Alice Martin is a marketing candidate with 5 years of experience. Core ATS skills include SEO, copywriting, and project management. Suitable for mid-level marketing roles requiring content execution and cross-functional coordination.

- **Run 2:** 
Alice Martin is a marketing candidate with 5 years of experience. Core ATS skills include SEO, copywriting, and project management. Suitable for mid-level marketing roles requiring content execution and cross-functional coordination.

- **Run 3:** 
Alice Martin is a marketing candidate with 5 years of experience. Core ATS skills include SEO, copywriting, and project management. Suitable for mid-level marketing roles requiring content execution and cross-functional coordination.

### Difference & Takeaway
- **Test A:** Stayed long and structured with headings and screening prompts, with Runs 1 and 2 matching and Run 3 shifting to `Core Skills`, `Potential Fit`, and `Recruiter Screen Priorities`.
- **Test B:** Stayed plain text, 3 sentences, with no greetings or extra commentary—and came out identical across all 3 runs.


## Format Tests
<!--
    Fill this in after Exercise 01.
    Document the 3 format experiments.
-->

**Format A — Labeled fields:**
**System prompt:**
 You are an HR recruiter. Always respond using these exact fields:
 PROFILE: [one sentence]
 STRENGTHS: [one sentence]
 WATCH OUT: [one gap or missing information]
 Never add anything outside these three fields.

**Result:**
 PROFILE: Sophie Bernard is a Business Administration graduate with three years of experience as a customer support manager.
 STRENGTHS: She brings strong conflict resolution skills, CRM tool proficiency, and fluent English.
 WATCH OUT: No work history details, metrics, or references are provided to verify her impact or leadership scope.

**Format B — Bullet list:**
**System prompt:**
 You are an HR recruiter. Always respond with a bullet list only.
 No introduction, no conclusion.
 Each bullet is one sentence maximum.

**Result:**
• Sophie Bernard holds a Bachelor's degree in Business Administration and has three years of experience as a customer support manager.
• Her core strengths include conflict resolution, CRM tool proficiency, and fluent English.
• Missing details such as employer history, team size, and performance metrics limit verification of her leadership scope.

**Format C — One-line verdict:**
**System prompt:**
 You are an HR recruiter. Respond with exactly one sentence.
 Start with SHORTLIST or PASS followed by a colon and your reason.

**Result:**
 SHORTLIST: Sophie Bernard combines a Bachelor's degree in Business Administration with three years of customer support management experience, conflict resolution skills, CRM proficiency, and fluent English.

**My recommendation to the hiring committee:**
Labeled fields (Format A) are the best option for an ATS workflow because fixed keys let parsers extract each section reliably without guessing sentence boundaries. Compared to bullet lists or a single verdict line, explicit field labels keep data structured and consistent across large candidate batches.
---

## Template vs. Article Prompt
Unlike the static `USER_PROMPT` in `article.py` that was tied to one fixed input, `USER_PROMPT_TEMPLATE` uses a `{candidate_profile}` placeholder so Python can inject each candidate's text dynamically at runtime. That separation lets you reuse the same system prompt and card layout across multiple candidates without rewriting the script or risking format drift.