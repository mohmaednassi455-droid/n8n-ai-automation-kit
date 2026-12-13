# n8n AI Automation Kit ⚡

Production-ready **n8n** workflow blueprints combining AI Agents, RAG (Qdrant / Supabase pgvector), local LLMs (Ollama), and webhooks for real-world business automation.

Built & maintained by **Mohamed Nasser** ([Belnasr Group](https://github.com/mohmaednassi455-droid)).

## Included Workflows

| Workflow | Use Case | Core Stack |
| :--- | :--- | :--- |
| `workflows/smart-clinic-ai-receptionist.json` | 24/7 Clinic FAQ & Appointment Triage Agent | Webhook, AI Agent (Ollama / OpenAI), Structured JSON Output, Calendar/Sheet Sync |
| `workflows/legal-rag-analyzer.json` | Automated Legal Document Q&A & Clause Extraction | Webhook, Text Splitter, Qdrant / pgvector, LLM Summarizer |
| `workflows/social-content-pipeline.json` | Multi-Platform Content Ideation & Scheduling | Schedule Trigger, AI Copywriter, Notion / Google Sheets, Webhook Publisher |

## Quick Start

1. Open your self-hosted or cloud **n8n** instance.
2. Go to **Workflows → Import from File** and select any `.json` file from `workflows/`.
3. Configure your own **Credentials** (OpenAI, Ollama, Qdrant, Supabase, or Webhook URLs) — no API keys are hardcoded.
4. Test with a sample payload before activating production triggers.

## License

MIT License — free to use, modify, and adapt for personal or commercial automation projects.
