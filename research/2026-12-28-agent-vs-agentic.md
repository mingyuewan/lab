# Research notes: AI Agent vs Agentic AI (Yarchi 2026-12-26)

## Primary sources verified

### Anthropic multi-agent research system (2025-06-13)
URL: https://www.anthropic.com/research/multi-agent-research-system

Key quotes/facts:
- "agents typically use about 4× more tokens than chat interactions, and multi-agent systems use about 15× more tokens than chats."
- Multi-agent (Opus 4 lead + Sonnet 4 subagents) outperformed single-agent Opus 4 by 90.2% on internal research eval.
- Parallelization (3-5 subagents + parallel tools) cut research time by up to 90% for complex queries.
- Token usage alone explained 80% of performance variance on BrowseComp.
- Explicit caveat: most coding tasks have fewer parallelizable parts; multi-agent not great when shared context or high inter-agent dependency is required.

### Vercel d0 tool reduction (Dec 2025)
URL: https://vercel.com/blog/we-removed-80-percent-of-our-agents-tools

- Original: ~17-18 specialized tools, success 4/5 (80%), avg 274.8s, ~102k tokens.
- New: bash in sandbox (+ SQL), success 5/5 (100%), avg 77.4s (3.5x), ~61k tokens (-37%).
- Condition: Cube semantic layer already structured as files; agent uses grep/cat/find/ls.

### Meta Thin Orchestrator (2026-10-19)
URL: https://engineering.fb.com/2026/10/19/ml-applications/thin-orchestrator-ai-agent-architecture/

- 1,300-line deterministic orchestrator routes 20+ workflows to 14 specialist subagents.
- Zero domain work in the router. 7-step protocol, only step 6 uses LLM (inside isolated subagent).
- Config prep: 3-4 days manual → under 1 hour.
- Previous single agent: success dropped to 10-20% without hand-written prompts (with prompts 70-80%).

### OpenAI Agents SDK
- maxTurns default = 10 (confirmed in Python and JS running agents docs).

## Author
@undefinedKi (Yarchi). Recurring poster on practical AI engineering. Related recent posts on project ideas and AI-native team workflows.

## Open questions / low confidence
- Exact "5 MCP servers → 58 tools + 55K tokens" figure not independently located.
- Precise size of Anthropic internal research eval and Meta single-agent numbers.
- Prompt caching 0.1x read cost is standard Anthropic pricing behavior but not re-verified in this pass for the exact claim.
