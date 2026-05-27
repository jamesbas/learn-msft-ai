# learn-msft-ai — Microsoft Foundry Hands-On Lab

A self-contained, beginner-friendly hands-on lab that teaches you how to build a **grounded, safe AI agent** on **Microsoft Foundry** — first with **no code in the new Foundry portal**, then by **recreating the same agent in Python** with both the **Microsoft Foundry SDK** and the **Microsoft Agent Framework**.

The lab is designed for people who are new to Microsoft Foundry, LLMs, and AI agents. By the end, you will have built the *same* agent two different ways and proven that the portal and SDK experiences are interchangeable.

---

## What you'll build

A **Microsoft Learn expert agent** that:

- Uses **`gpt-5.4-mini`** as its underlying model.
- Is **grounded** in files you upload (Azure architecture PDF + this lab) via the built-in File Search tool.
- Calls the public **Microsoft Learn MCP server** (`https://learn.microsoft.com/api/mcp`) to pull authoritative documentation at runtime.
- Is protected by a **custom Azure Content Safety filter** (Prompt Shields, harm categories, groundedness detection).
- Answers questions with **cited Markdown links** back to your files and to Microsoft Learn.

You will also (optionally) **evaluate** the agent with Foundry Evaluations and **orchestrate** it inside a Foundry Workflow.

---

## Repository contents

| File | Purpose |
|---|---|
| [hands-on-lab.md](hands-on-lab.md) | The lab itself — read this top to bottom. |
| [azure-architecture-web-apps.pdf](azure-architecture-web-apps.pdf) | Sample grounding document used in Module 4 (File Search). |
| [README.md](README.md) | This file. |

---

## Lab structure

The lab is organized into a short concept tour, eight core modules, and two optional modules:

- **Part 0** — Concepts: what Foundry, agents, grounding, MCP, and Content Safety actually are.
- **Part 1** — Prerequisites (Azure subscription, model quota, local tooling).
- **Part 2** — Tour of the **new Microsoft Foundry portal** (top-right navigation, Build tab, side-panel).
- **Module 1** — Create a Foundry project (standalone resource — no Hub).
- **Module 2** — Deploy the **`gpt-5.4-mini`** model.
- **Module 3** — Create the agent in the portal (instructions + new parameters: Text format, Tool usage, Reasoning Effort).
- **Module 4** — Ground the agent with uploaded files via **Tools → Upload files**.
- **Module 5** — Add a custom **Content Safety** filter with Prompt Shields and groundedness detection.
- **Module 6** — Connect the agent to the **Microsoft Learn MCP server**.
- **Module 7** — Recreate the agent in **VS Code** with the **Microsoft Foundry SDK** (Python).
- **Module 8** — Recreate the agent with the **Microsoft Agent Framework**.
- **Module 9** *(optional)* — Score the model and the agent with **Foundry Evaluations**.
- **Module 10** *(optional)* — Compose a simple **Foundry Workflow** around the agent.
- **Part 11** — Cleanup.
- **Appendix A/B** — Troubleshooting and Glossary.

Estimated total time: **~2 hours** (add ~30 min if you do the optional modules).

---

## Prerequisites

You need all of the following before starting:

1. An **Azure subscription** with permission to create resources (Owner or Contributor on a resource group).
2. **Model quota for `gpt-5.4-mini`** (or `gpt-4o` as a fallback) in a supported region — `eastus2`, `swedencentral`, or `westus3` are good choices.
3. A **modern web browser** for the portal modules.
4. For the code modules (7, 8, and optionally 9):
   - [Visual Studio Code](https://code.visualstudio.com/)
   - [Python 3.10+](https://www.python.org/downloads/)
   - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) (`az login` must work)
   - VS Code extensions: **Python** and (recommended) **Microsoft Foundry**.

> **Portal note:** This lab targets the **new Microsoft Foundry portal** experience — confirm the **"New Foundry"** toggle in the header at <https://ai.azure.com> is **on** before you begin. The navigation differs from the older Azure AI Foundry / AI Studio experience.

---

## How to use this lab

1. **Clone or download** this repository to your machine.
   ```powershell
   git clone <this-repo-url>
   cd learn-msft-ai
   ```
2. **Open the folder in VS Code** so you can read [hands-on-lab.md](hands-on-lab.md) in the preview pane while you click through the portal in a side-by-side browser window.
   ```powershell
   code .
   ```
3. **Follow [hands-on-lab.md](hands-on-lab.md) in order.** Each module builds on the previous one. Do not skip Modules 1–3.
4. When you reach **Module 4**, upload both [azure-architecture-web-apps.pdf](azure-architecture-web-apps.pdf) *and* [hands-on-lab.md](hands-on-lab.md) to the agent — those are the two grounding files used throughout the rest of the lab.
5. When you finish, run the **Part 11 – Cleanup** steps to remove the Azure resources and avoid ongoing charges.

---

## Cost and safety notes

- The lab provisions a **single Foundry resource**, **one model deployment**, **one agent**, and a **small managed vector store**. Expected cost if you complete and clean up the same day: **a few US dollars or less**, dominated by model inference tokens.
- The Microsoft Learn MCP server is **free and public** — no key required.
- **Always run Part 11 – Cleanup** when you're done. Leaving the model deployment running will continue to accrue charges even if you don't call it.
- Do not upload **confidential or regulated** content to the agent's File Search during this lab — treat the uploaded files as if they were public.

---

## Troubleshooting

If something goes wrong, check **Appendix A – Troubleshooting** in [hands-on-lab.md](hands-on-lab.md) first. The most common issues are:

- `az login` session expired → re-run `az login`.
- Deployment name in `.env` doesn't match the portal → check **Build → Models**.
- Missing RBAC on the Foundry resource → assign **Azure AI User** via the Azure portal → **Access control (IAM)**.
- Custom content filter too strict → relax one severity level on `cf-learn-agent-strict`.

---

## License

This lab content is provided for educational purposes. The sample [azure-architecture-web-apps.pdf](azure-architecture-web-apps.pdf) is Microsoft public documentation and remains the property of Microsoft Corporation.
