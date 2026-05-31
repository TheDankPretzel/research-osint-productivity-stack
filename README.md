# Research, OSINT & Multi-Agent AI Productivity Stack

High-impact tools, systems, and automations for heavy research, OSINT, daily briefings, and multi-agent AI workflows. Emphasis on **local-first**, **Obsidian-centric**, high-autonomy setups (aligns with Hermes + local storage preferences).

## Core Principles
- **Local-first & Privacy**: Prioritize self-hosted, Ollama/local LLMs, zero external API dependency where possible.
- **Obsidian as PKM Hub**: Central vault for notes, linked thinking, daily briefings, OSINT graphs.
- **Automation & Friction Reduction**: Telegram ingestion, agentic research pipelines, templated workflows.
- **Multi-Agent Collaboration**: Specialized agents for research, analysis, synthesis, verification.
- **Reproducibility & Quality**: Citations, source credibility, confidence scoring, versioned outputs.

## High-Impact Tools & Repos Discovered

### Obsidian-Centric Research & PKM
- **research-workflow** (TimSimpsonJr/research-workflow): Claude Code plugin that turns topics into fully-sourced, interlinked Obsidian notes. Features confidence-gated multi-hop search, source tiering, frontmatter, wikilinks, citations. Supports local Ollama. *High impact for automated OSINT note generation.*
- **claudian** (YishenTu/claudian): Obsidian plugin embedding Claude (or local models) as AI collaborator directly in vault.
- **obsidian-claude-pkm** (ballred/obsidian-claude-pkm): Complete starter kit for Obsidian + Claude personal knowledge management.
- **claude-code-obsidian-starter** (ArtemXTech/claude-code-obsidian-starter): Pre-configured vault for projects, tasks, daily routines.
- **khoj** (khoj-ai/khoj): Self-hostable AI second brain. Local LLMs, custom agents, scheduled automations, deep research from docs + web. Perfect for daily briefings and RAG over research corpus.
- **ekphos** (hanebox/ekphos): Lightweight terminal-based markdown research tool inspired by Obsidian – fast navigation for power users.
- **obsidian-pm** (StepanKropachev/obsidian-pm): Native project management (Gantt, Kanban, tables) inside Obsidian vault. Great for tracking OSINT cases.
- **tg2obsidian** (dimonier/tg2obsidian): Telegram bot that pulls messages/groups directly into local Obsidian vault. *Critical for daily briefings and Telegram-sourced intel capture.*

### Multi-Agent AI Frameworks (Local)
- **ai-research-agent-system** (nehru/ai-research-agent-system): CrewAI + Ollama. Four agents (Research, Analysis, Writing, Management) for comprehensive local research reports. ChromaDB memory, zero API costs.
- **agno-reasoning-agents-local** (lesteroliver911/agno-reasoning-agents-local): Agno multi-agent with Qwen3 via Ollama. Local reasoning, evidence evaluation, complex topic analysis.
- **scientific-assistant** (Geobatpo07/scientific-assistant): Research-grade local-first multi-agent for scientific analysis, symbolic math, RAG document intelligence.
- **Agentic-AI** (eyosiasbisrat/Agentic-AI): Lightweight autonomous agents with reasoning, planning, memory, tool-use, multi-agent collab. Supports local models.
- **EthosAI** (mpuri1/EthosAI): CrewAI + local RAG for governance/research, specialized agent teams.

### Additional Productivity Enablers
- **GitSync** (ViscousPot/GitSync): Mobile Git client for syncing Obsidian vaults (research on the go).
- Obsidian templates and vertical tabs plugins for better organization of large research vaults.

## Recommended Workflow Automations & Systems

### 1. Daily Briefing Pipeline
- Use **tg2obsidian** + Obsidian daily notes template.
- Trigger **khoj** scheduled agents or research-workflow for auto-summarizing new intel into linked notes.
- Multi-agent system (e.g., ai-research-agent-system) to generate briefing reports with sources.

### 2. OSINT Research Loop
- Start with research-workflow or khoj for initial deep research → auto-creates Obsidian notes with citations.
- Feed into multi-agent crew (Research + Analysis + Verification agents) for deeper synthesis.
- Store all in Obsidian graph for connection discovery. Use obsidian-pm for case tracking.

### 3. Multi-Agent AI Orchestration
- Deploy local frameworks (CrewAI/Ollama or Agno) alongside Hermes.
- Agents specialized for: Source scraping/verification, entity extraction, narrative synthesis, bias detection.
- Memory via ChromaDB or local vector stores; outputs committed to Obsidian vault.
- High autonomy: Schedule recurring research tasks.

### 4. Friction Reducers
- **Obsidian + Local LLM plugins**: Real-time AI assistance without leaving vault.
- **Linked data & templates**: Standardized frontmatter for OSINT (credibility, date, sources).
- **Version control**: Git for vault + research outputs.
- **Terminal tools** (ekphos) for quick CLI research sessions.

## Implementation Priority
1. Set up Obsidian vault with tg2obsidian + khoj/research-workflow.
2. Deploy 1-2 local multi-agent frameworks (start with ai-research-agent-system or agno-reasoning-agents-local).
3. Create custom daily briefing templates and agent prompts tailored to OSINT.
4. Integrate GitSync for cross-device access.
5. Iterate with Obsidian graph analysis and agent feedback loops.

This stack maximizes output quality through automation, local control, and seamless human-AI collaboration while minimizing context-switching and external dependencies.

*Research compiled via GitHub exploration on 2026-05-31. All tools emphasize local execution and Obsidian integration.*
