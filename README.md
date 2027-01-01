# LLM-Review.com — 2027 Open LLM API, AI Agent & Workflow Benchmark Dataset (v2.0.0)

An open, deterministic, CC-BY-4.0 benchmark dataset of **111 verified LLM APIs, AI coding IDEs, AI workflow automation platforms, RAG & multi-agent builders, AI voice/video studios, AI writing/SEO tools, and AI cloud/VPS hosts**, compiled strictly from published official 2026–2027 vendor pricing schedules and technical documentation.

## Live Interactive Tools & 2027 Benchmarks
- **Live 111-Platform Spec Database:** [https://llm-review.com/database/](https://llm-review.com/database/)
- **Live 2027 LLM API Pricing Table (Per 1M Tokens):** [https://llm-review.com/llm-pricing/](https://llm-review.com/llm-pricing/)
- **Verified 2027 AI SaaS Free Trials, Credits & Offers:** [https://llm-review.com/deals/](https://llm-review.com/deals/)
- **LLM API Token & Agent Cost Calculator:** [https://llm-review.com/calculators/ai-api-token-cost/](https://llm-review.com/calculators/ai-api-token-cost/)
- **Workflow Automation Cost Calculator (Zapier vs. Make vs. n8n):** [https://llm-review.com/calculators/automation-cost/](https://llm-review.com/calculators/automation-cost/)
- **Context Window vs. Compact RAG Cost Calculator:** [https://llm-review.com/calculators/context-rag-cost/](https://llm-review.com/calculators/context-rag-cost/)
- **AI Voice & Video Cost Calculator:** [https://llm-review.com/calculators/ai-voice-video-cost/](https://llm-review.com/calculators/ai-voice-video-cost/)
- **Deterministic Spec Score Methodology (v1.0):** [https://llm-review.com/methodology/spec-score/](https://llm-review.com/methodology/spec-score/)

## Flagship 2027 Pricing & Architecture Guides
- [GPT-5 vs. Claude Sonnet 5 vs. DeepSeek V4 & Gemini 2.5 API Pricing (2027)](https://llm-review.com/guides/gpt-5-vs-claude-sonnet-5-vs-deepseek-v4-api-pricing-2027/)
- [Cursor New Pricing (2027): $8 Plus vs. $30 Premium, Prepaid API Credits & Windsurf](https://llm-review.com/guides/cursor-new-pricing-vs-windsurf-and-replit-2027/)
- [Bolt.new vs. Lovable vs. Replit Agent Pricing (2027)](https://llm-review.com/guides/bolt-new-vs-lovable-vs-replit-agent-pricing-2027/)
- [Vapi vs. Retell AI vs. ElevenLabs ConvAI Voice Agent Pricing (2027)](https://llm-review.com/guides/vapi-vs-retell-vs-elevenlabs-convai-pricing-2027/)
- [Activepieces vs. Make.com vs. n8n Pricing (2027 Cost Math)](https://llm-review.com/guides/activepieces-vs-make-vs-n8n-pricing-2027/)
- [Glean Pricing & Enterprise RAG Alternatives (2027)](https://llm-review.com/guides/glean-pricing-and-enterprise-rag-alternatives-2027/)
- [Hostinger VPS vs. Cloudways Managed Cloud Pricing (2026–2027)](https://llm-review.com/guides/hostinger-vps-pricing-vs-cloudways-2026/)
- [Best AI Shorts & Viral Clipping Tools: OpusClip vs. Submagic vs. Descript](https://llm-review.com/guides/best-ai-shorts-clipping-tools/)

## Dataset Files (`v2.0.0` — 111 Scored Platforms)
- `ai-stack-benchmarks.csv` — Flat CSV table of all 111 scored platforms with normalized 10k-unit cost, integrations, hosting control, and deterministic 0–100 Spec Score.
- `ai-stack-benchmarks.json` — Structured JSON mirror with typed numeric metrics and booleans.
- `catalog-lookup.json` — Lightweight slug-to-score lookup table for programmatic analysis.

## Categories Included (`111` Platforms across 8 AI-Native Categories)
1. **LLM APIs & Models (`18`):** Claude 3.7 Sonnet, Claude 3.5 Haiku, OpenAI GPT-4o / mini / o3-mini, Gemini 2.5 Pro / Flash, DeepSeek V3 / R1, Meta Llama 4 Maverick / Scout, Mistral Large 2, Cohere Command R+, Qwen 2.5 Max, Grok 3 API, Perplexity Sonar API, Amazon Nova Pro, Groq Cloud LPU
2. **Workflow Automation (`18`):** Make.com, n8n, Zapier, Activepieces, Pipedream, Relay.app, Gumloop, Latenode, Pabbly Connect, Workato, Tray.ai, Bardeen, IFTTT, Windmill, Trigger.dev, Inngest, Integrately, Albato
3. **AI Agents & RAG (`18`):** CustomGPT.ai, MindStudio, Voiceflow, Botpress, Relevance AI, Dify, Flowise, Stack AI, Lindy, Airtable, Notion, CrewAI, LangGraph & LangSmith, Cassidy AI, Dust.tt, Glean, Intercom Fin AI, Ada AI
4. **AI Coding & Builders (`14`):** Cursor, Windsurf, Bolt.new, Lovable, v0 by Vercel, Replit Agent, Claude Code, GitHub Copilot, Cline, Aider, Devin, Augment Code, Tabnine, Builder.io
5. **AI Writing & SEO (`14`):** Jasper, Writesonic, Copy.ai, Framer, Surfer SEO, Frase, Scalenut, Anyword, Webflow, KoalaWriter, Rytr, Sudowrite, Gamma, Grammarly Pro
6. **AI Voice & Audio (`11`):** ElevenLabs, Cartesia, Murf AI, Fish Audio, Deepgram, Speechify Studio, PlayHT, WellSaid Labs, AssemblyAI, Vapi, Retell AI
7. **AI Video & Avatars (`12`):** OpusClip, Submagic, Synthesia, Descript, HeyGen, Runway, Kapwing, Kling AI, Pika, Luma Dream Machine, Riverside AI, InVideo AI
8. **AI Cloud & VPS Hosting (`6`):** Cloudways, Hostinger VPS, DigitalOcean, RunPod, Together AI, Fireworks AI

## Schema & Deterministic Spec Score (0–100)
Every platform is scored reproducibly across six weighted criteria (total = 100%):
1. **Cost Efficiency (25%)** — Effective monthly USD cost at a standardized category volume (`effective_cost_10k_usd`), plus `+8` adjustment for per-run / runtime billing (`billing_per_run`).
2. **Integrations Ecosystem (20%)** — Published native integrations/connectors count (`native_integrations`).
3. **AI & LLM Depth (20%)** — Native multi-model agents, BYOK support, and RAG depth (`ai_depth`), plus `+6` adjustment for MCP / structured tool-calling (`mcp_support`).
4. **API & Extensibility (15%)** — Webhooks, REST/GraphQL APIs, custom JS/Python code steps, CLI/SDK (`api_flexibility`).
5. **Hosting & Control (10%)** — Open-source self-hosting (`open_source_core`), VPC/EU data residency (`hosting_control`).
6. **Free Tier Value (10%)** — Permanent free tier generosity & commercial usability (`free_generosity`).

## License & Citation
Released under **CC-BY-4.0** by [LLM-Review.com](https://llm-review.com/). Please attribute `https://llm-review.com/` when citing or remixing this dataset. Vendor pricing corrections: `partners@llm-review.com`.
