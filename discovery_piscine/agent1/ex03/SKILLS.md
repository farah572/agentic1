# SKILLS.md — HR Recruiter
<!--
    This is your HR SKILLS.md — a new file for a new role.
    Do not overwrite your journalist SKILLS.md from the previous project.
    You will need both files in the next project.

    Fill in each section as you complete the exercises.
-->

## Chosen Approach
Separating the system prompt from the user prompt turns the recruiter role, length cap, and no-commentary rules into fixed constraints instead of per-message guesses. In my initial runs, drift and extra commentary still appeared when system constraints were not strictly applied, showing why a dedicated system layer—and testing it—is essential before automating dozens of profiles.

## Robustness Rules
1. **Explicitly handle missing or empty data.** Tell the model what to output when a field is `unknown` or missing (for example, write `"Not specified"` instead of guessing), otherwise it will either invent details or break your layout.
2. **State both what to include and what to forbid.** Define the exact structure you want (labeled fields or plain prose) and explicitly ban greetings, extra commentary, and unwanted formatting like bullet points when prose is required.
3. **Test across edge cases before scaling.** Always run the same system prompt against a normal profile, a dense/senior profile, and an incomplete profile to catch drift, truncation, or formatting breaks early.