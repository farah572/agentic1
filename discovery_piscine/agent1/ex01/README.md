## System Prompt Observations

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
