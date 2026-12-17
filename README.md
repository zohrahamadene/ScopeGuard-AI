# ScopeGuard AI

**Compare incoming client emails against your original agreement, flag hidden scope creep, and draft a polite, firm reply in seconds.**

🔗 **Live Demo:** [Try ScopeGuard AI here](https://zohrahamadene.github.io/ScopeGuard-AI/)

## Why I Built It
Freelancers and small businesses frequently lose time and revenue to unbilled "quick tweaks," early previews, and extra meetings that were never in the original contract. ScopeGuard AI acts as a lightweight project manager that spots those shifts before you say yes.

## What It Does
* **Prior Agreement vs. Request Comparison:** Extracts key terms (deliverables, revision limits, deadline, fee) and compares them against incoming client requests.
* **Scope Risk Meter (0–100):** Scores overall scope-creep risk and highlights exact quoted trigger phrases from the client's email.
* **Interactive Pre-Reply Checklist:** Check or uncheck clarifying questions to dynamically update your drafted response.
* **3-Tone Reply Drafts:** Switch between *Warm & Collaborative*, *Firm & Professional*, and *Executive & Concise*, then copy or download the full report as a `.txt` file.

## How It Works
Built as a self-contained single-file web app (`index.html`) using a deterministic client-side heuristic engine with 100% inline CSS and JavaScript—allowing instant testing in any browser with zero logins or API keys required.

## Next Steps
* Connect an LLM API backend for deeper semantic contract parsing across PDF/DOCX attachments.
* Add custom hourly/change-order rate estimates.
