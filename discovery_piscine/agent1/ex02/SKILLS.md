# SKILLS.md — HR Recruiter
<!--
    This is your HR SKILLS.md — a new file for a new role.
    Do not overwrite your journalist SKILLS.md from the previous project.
    You will need both files in the next project.

    Fill in each section as you complete the exercises.
-->

## Chosen Approach
Separating the system prompt from the user prompt turns the recruiter role, length cap, and no-commentary rules into fixed constraints instead of per-message guesses. In my initial runs, drift and extra commentary still appeared when system constraints were not strictly applied, showing why a dedicated system layer—and testing it—is essential before automating dozens of profiles.

## Chosen Format
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

Labeled fields provide predictable keys that ATS software and hiring reviewers can parse without ambiguity.