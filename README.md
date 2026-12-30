# Lab 1: User Prompt Techniques (Cloud After Dark)

Welcome to **Week 1: AI Foundations**! In this hands-on, interactive GitHub lab, you'll practice **Immediate Context** by taking one real-world task and running it through **3 progressively stronger User Prompt techniques**: Zero-Shot, Few-Shot, and Reasoning + Structured Output.

<details>
<summary><strong>Quick Overview: Prompt vs. Skill vs. Agent</strong></summary>

| Concept | What it is | Context Scope | Example |
| :--- | :--- | :--- | :--- |
| **Prompt** *(This Lab)* | A one-off request you type right now | Immediate (one turn) | *"Help me plan my next step"* |
| **Custom Instructions** *(Lab 2)* | Persistent rules & persona always loaded in the background | Always on for the repo | `.github/copilot-instructions.md` or `AGENTS.md` |
| **Skill** | A reusable playbook of steps/templates loaded only when needed | On-demand | `SKILL.md` for creating new labs |
| **Agent** | An AI worker that uses prompts, instructions, and skills to take actions autonomously | Task-to-completion | Copilot Coding Agent opening a PR |
</details>

GitHub Actions will automatically guide you step by step inside **Issue #1** and check your work every time you commit.

[![Start Lab](https://img.shields.io/badge/Start_Lab-Use_This_Template-025A9C?style=for-the-badge&logo=github)](https://github.com/EmanuelBurgess/cloudafterdark-lab1-prompt-techniques/generate)

*(Tip: Right-click either button → **Open link in new tab**, or middle-click, to keep these instructions open.)*

![Lab 1 Workflow: Launch, Build & Test, Push & Verify](assets/lab1-workflow.png)

![Setting up your lab... wait ~20–30 seconds](assets/setting-up-lab.svg)

[![Open Issues](https://img.shields.io/badge/Open_Issues-Issue_%231-F97316?style=for-the-badge&logo=github)](../../issues)

*(Tip: Only works after you start the lab by clicking "USE THIS TEMPLATE".)*

---

## How This Lab Works

No local Python, Git, or terminal setup is required. Everything runs right in your browser:

1. **Launch:** Click the **Start Lab** button above (or the green **Use this template** → **Create a new repository** button).
   - Name your repo (e.g., `my-lab1-prompt-techniques`)
   - Set visibility to **Public** so you don't use up private GitHub Actions minutes
   - Click **Create repository**
2. **Wait ~20–30 seconds** for GitHub Actions to set up your lab.
3. **Open the `Issues` tab** (or click **Open Issues** above) and click **Issue #1** — your interactive instructions will be waiting there.
4. **Complete each step** by creating or editing the requested files directly on GitHub and committing to `main`.
5. **Check your feedback:** Each time you commit, the bot runs automatically and posts a new comment in **Issue #1** telling you whether you passed or what to adjust.

---

## What You'll Build

- **`prompts.md`** — One real task rewritten three ways to test how prompt structure changes AI output:
  - **1. Zero-Shot:** Asking the AI cold with no examples or formatting rules
  - **2. Few-Shot:** Showing 1–2 concrete examples of the tone or structure you want
  - **3. Reasoning & Structured Output:** Asking for step-by-step thinking plus a strict output format (table, checklist, or JSON)
- **`results.md`** — A side-by-side comparison of all three outputs run in **Google AI Studio** (free, no API key needed) **or** the **Gemini web app**, plus a short reflection on which technique gave the best result.

---

## Troubleshooting

- **Don't see Issue #1 after 30 seconds?**
  Go to **Settings → Actions → General**, make sure **Read and write permissions** is selected under *Workflow permissions*, click **Save**, then go to the **Actions** tab and run the starter workflow manually.

---

**Cloud After Dark** • [cloudafterdark.com](https://www.cloudafterdark.com) • Week 1: AI Foundations
