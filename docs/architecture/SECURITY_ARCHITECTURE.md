# Security architecture

> Derived from this repository by static inspection on 2026-12-24. Heuristic, needs human triage. Nothing here is a certification, audit result or measured value; unknowns say NOT DOCUMENTED / NOT ASSESSED.

## Static findings

| Control | Finding |
|---|---|
| Authentication/session code present | True |
| Route guard middleware | False |
| Role/permission terms in code | True |
| Parameterised SQL seen ($1) | False |
| SQL built from template strings | False |
| Input validation library | True |
| Security headers configured | False |
| eval/dangerouslySetInnerHTML | True |
| Possible hardcoded secret | True |
| Personal-data columns in migrations | none seen |

## OWASP Top 10 (2021) coverage

All ten categories: NOT TESTED (no DAST/pen test run). Rows above are code heuristics only.

## Secrets

Environment variable names: ADAPTER_MODEL, ANTHROPIC_API_KEY, ARCADE_API_KEY, BASE_MODEL, BRIGHTDATA_API_KEY, BRIGHT_DATA_API_TOKEN, BROWSERBASE_API_KEY, CLEANLAB_API_KEY, CODEX_API_KEY, COMET_API_KEY, E2B_API_KEY, FIRECRAWL_API_KEY, GROQ_API_KEY, GROUNDX_API_KEY, HF_HOME, HF_HUB_ENABLE_HF_TRANSFER, HF_TOKEN, HF_USERNAME, HF_XET_HIGH_PERFORMANCE, LINKUP_API_KEY, MCP_URL, MINIMAX_API_KEY, MOCK_AGENT_RESPONSE, NEXT_PUBLIC_CONVEX_URL, NEXT_PUBLIC_CREWAI_URL, OPENAI_API_KEY, OPENROUTER_API_KEY, OUTPUT_REPO, TYPEFULLY_API_KEY. Values must never be committed.

## Open security work

- No security headers in next.config
- No middleware route guard found
- Possible hardcoded secret (triage)
