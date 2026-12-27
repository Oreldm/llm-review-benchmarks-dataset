# LLM-Review.com — Open AI Workflow, Agent & LLM Stack Benchmark Dataset (v1.0.0)

An open, deterministic, CC-BY-4.0 benchmark dataset of **47 AI workflow automation, AI agent, LLM writing, AI voice, AI video, and creator SaaS platforms**, compiled strictly from published official vendor pricing schedules and technical documentation.

- **Live Interactive Database:** [https://llm-review.com/database/](https://llm-review.com/database/)
- **LLM API Token & Agent Cost Calculator:** [https://llm-review.com/calculators/ai-api-token-cost/](https://llm-review.com/calculators/ai-api-token-cost/)
- **Workflow Automation Cost Calculator (Zapier vs Make vs n8n):** [https://llm-review.com/calculators/automation-cost/](https://llm-review.com/calculators/automation-cost/)
- **Claude 3.7 vs GPT-4o vs Gemini 2.5 vs DeepSeek V3 Pricing Guide:** [https://llm-review.com/guides/claude-vs-gpt-vs-gemini-vs-deepseek-pricing/](https://llm-review.com/guides/claude-vs-gpt-vs-gemini-vs-deepseek-pricing/)
- **Deterministic Spec Score Methodology (v1.0):** [https://llm-review.com/methodology/spec-score/](https://llm-review.com/methodology/spec-score/)

## Dataset Files
- `ai-stack-benchmarks.csv` — Flat 22-column CSV table (47 scored tools).
- `ai-stack-benchmarks.json` — Structured JSON mirror with typed numbers and booleans.

## Schema & Deterministic Spec Score (0–100)
Every tool is scored reproducibly across six weighted criteria (total = 100%):
1. **Cost Efficiency (25%)** — Effective monthly USD cost at a standardized category volume (`effective_cost_10k_usd`), plus `+8` adjustment for per-run / runtime billing (`billing_per_run`).
2. **Integrations Ecosystem (20%)** — Published native integrations/connectors count (`native_integrations`).
3. **AI & LLM Depth (20%)** — Native multi-model agents, BYOK support, and RAG depth (`ai_depth`), plus `+6` adjustment for MCP / structured tool-calling (`mcp_support`).
4. **API & Extensibility (15%)** — Webhooks, REST/GraphQL APIs, custom JS/Python code steps, CLI/SDK (`api_flexibility`).
5. **Hosting & Control (10%)** — Open-source self-hosting (`open_source_core`), VPC/EU data residency (`hosting_control`).
6. **Free Tier Value (10%)** — Permanent free tier generosity & commercial usability (`free_generosity`).

## Categories Included (`47` Platforms)
- **Workflow Automation (`14`):** Make.com, n8n, Zapier, Activepieces, Pipedream, Relay.app, Gumloop, Latenode, Pabbly Connect, Workato, Tray.ai, Bardeen, IFTTT, Windmill
- **AI Agents & Data Ops (`11`):** CustomGPT.ai, MindStudio, Voiceflow, Botpress, Relevance AI, Dify, Flowise, Stack AI, Lindy, Airtable, Notion
- **AI Writing & Product (`4`):** Jasper, Writesonic, Copy.ai, Framer
- **AI Voice & Audio (`6`):** ElevenLabs, Cartesia, Murf AI, Fish Audio, Deepgram, Speechify Studio
- **AI Video & Editing (`6`):** OpusClip, Synthesia, Descript, HeyGen, Runway, Kapwing
- **Email & Creator Stack (`6`):** Kit, beehiiv, ActiveCampaign, MailerLite, Brevo, Resend

## License & Citation
Released under **CC-BY-4.0** by [LLM-Review.com](https://llm-review.com/). Attribution to `https://llm-review.com/` is appreciated when citing or remixing this dataset.
