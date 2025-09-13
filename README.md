# n8n Projects Collection

This repository contains multiple n8n workflows (JSON exports) and supporting assets. Each folder is an individual n8n workflow or related project. This top-level README summarizes each project and how to import/use the workflows.

## Projects

- `AgentGPT using n8n/` — AgentGPT: a multi-agent chatbot built with n8n. See `AgentGPT using n8n/README.md` for full details and the workflow file `AgentGPT.json` (diagram: `AgentGPT_Workflow.png`).
- `AI Meeting Notes Agent with Google Meet Auto-Scheduling/` — AI Meeting Notes + auto-scheduling via Google Meet. Workflow: `AI Meeting Notes Agent with Google Meet Auto-Scheduling.json`.
- `chatBot/` — Simple chat bot using n8n agent trigger and OpenAI (`chatBot.json`).
- `chatbot with vector_stores/` — RAG-style chatbot that uploads files, creates embeddings, and queries a vector store (`chatbot with vector_stores.json`).
- `Demo_ RAG in n8n/` — Demo for Retrieval-Augmented Generation in n8n (`Demo_ RAG in n8n.json`).
- `Extract and Clean YouTube Video Transcripts with RapidAPI/` — Extracts and cleans YouTube transcripts using RapidAPI, then cleans text for downstream summarization (`Extract and Clean YouTube Video Transcripts with RapidAPI.json`).
- `GitHub Commit → Code Review Agent/` — Watches GitHub commits and runs a code-review assistant workflow (`GitHub Commit → Code Review Agent.json`).
- `Level 2 task in my n8n automation course/` — Course task/workflow for n8n automation course (`Level 2 task in my n8n automation course.json`).
- `My workflow/` — Misc personal workflow export (`My workflow.json`).
- `simple chatbot/` — Another simple chatbot workflow (`simple chatbot.json`).
- `WhatsApp Auto Reply Bot/` — WhatsApp (and social) auto-reply bot with memory and OpenAI integration (`WhatsApp Auto Reply Bot.json`).
- `YouTube Chat Summarizer/` — YouTube Transcript Summarizer: extracts transcripts and summarizes into 5 bullet points. See `YouTube Chat Summarizer/README.md` and workflow files `YouTube Chat Summarizer.json` and `main.json`.

## How to use these workflows

1. Install and run n8n (https://n8n.io/).
2. Open the n8n editor UI.
3. For each project folder, import the corresponding `.json` workflow file (Editor → Workflow → Import from file).
4. Configure credentials required by the workflow (OpenAI, Google, RapidAPI, WhatsApp, GitHub, etc.). Credentials are **not** included in the exported JSON and must be added in your n8n instance.
5. Activate the workflow if you want it to run automatically.

## Notes and security

- API keys and credentials are not stored in these exports. Add them inside your n8n instance before activating workflows.
- Some workflows include example code and placeholders (for example, RapidAPI keys, phone ids, or owner/repo values). Replace those with your own values.

## Contributing

If you have improvements or fixes for any workflow, please open an issue or submit a pull request with a clear description and a tested workflow export.

## Acknowledgements

These workflows use n8n and OpenAI (and other APIs such as RapidAPI) to build no-code AI agents.

---

If you'd like, I can:

- Expand each project entry with a 2–3 line summary extracted from the workflow JSON and add direct example screenshots.
- Generate a one-click import guide for each workflow listing required credentials and expected webhook URLs.

Tell me which extras you'd like and I will add them.
