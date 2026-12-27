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

## Format Robustness
- **Which candidate broke the format and what happened:** The third candidate (`unknown`) tested the format limits because every field lacked real data; without explicit fallback instructions, the model either left sections blank, dropped bullets, or invented vague placeholders to fill the template.
- **How I handled the incomplete profile:** I added a strict rule telling the model to write `"Not specified"` in the labeled version—and to state clearly that the profile is incomplete in the prose version—instead of guessing missing details.
- **How I adapted the system prompt for the prose version:** I kept the exact same information requirements (name/role, up to 3 core skills, and a one-sentence verdict) and missing-data safeguards, while removing all field labels and bullet points and instructing the model to write 2–3 plain sentences only.