# MCP-server leaderboard — what popular published servers charge your context window

_Generated 2026-12-04 by [`experiments/mcp_leaderboard.py`](../experiments/mcp_leaderboard.py); tokenizer: **tiktoken-approx**. Each server was installed and run locally in an isolated env (`uvx` / `npx -y`), its advertised tool list fetched over stdio with **no credentials** (dummy env vars only where a server refuses to boot without them), and scored exactly like `lap lint --mcp`: menu (bucket A) tokens + M-rule hygiene + the composite grade (result sub-score skipped - tool listings don't declare response shapes). Same method as the [OpenAPI leaderboard](LEADERBOARD.md)._

**23 servers reachable, 495 tools; their menus total 134,727 tokens per session before the first user message** - a compact rendering of the same tools would cost 8,271 (94% less). Every session with these servers connected pays the menu whether the tools are used or not ([cache math](CACHE-ECONOMICS.md): caching discounts the price, not the context).

| server | by | tools | menu tok | tok/tool | compact | saved | findings (warn/info) | grade |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| datadog-mcp (@us-all) | community | 166 | 28,835 | 174 | 2,799 | 90% | 1/25 | **B** (82) |
| notion-mcp-server | Notion | 24 | 21,411 | 892 | 400 | 98% | 25/14 | **F** (19) |
| firecrawl-mcp | Firecrawl | 34 | 21,358 | 628 | 1,088 | 95% | 16/29 | **F** (29) |
| excel-mcp-server | community | 46 | 16,267 | 354 | 862 | 95% | 7/47 | **D** (48) |
| easy-notion-mcp | community (Grey-Iris) | 43 | 10,339 | 240 | 669 | 94% | 4/1 | **B** (76) |
| yfmcp (Yahoo Finance) | community | 15 | 4,891 | 326 | 265 | 95% | 1/2 | **C** (69) |
| playwright-mcp | Microsoft | 25 | 4,634 | 185 | 324 | 93% | 2/7 | **B** (76) |
| arxiv-mcp-server | community | 19 | 4,208 | 221 | 312 | 93% | 0/5 | **B** (76) |
| aws-documentation-mcp | AWS Labs | 5 | 3,772 | 754 | 81 | 98% | 4/0 | **F** (29) |
| server-everything | official reference | 23 | 3,437 | 149 | 210 | 94% | 0/6 | **B** (84) |
| server-filesystem | official reference | 16 | 3,280 | 205 | 154 | 95% | 0/1 | **B** (81) |
| mcp-server-datadog (winor30) | community (winor30) | 21 | 2,497 | 119 | 316 | 87% | 0/13 | **B** (81) |
| server-memory | official reference | 9 | 1,997 | 222 | 92 | 95% | 0/1 | **B** (79) |
| wikipedia-mcp | community | 22 | 1,936 | 88 | 235 | 88% | 0/18 | **B** (83) |
| mcp-server-git | official reference | 14 | 1,880 | 134 | 174 | 91% | 2/12 | **B** (70) |
| context7 | Upstash | 2 | 1,201 | 600 | 37 | 97% | 1/0 | **D** (44) |
| duckduckgo-mcp-server | community | 3 | 1,063 | 354 | 50 | 95% | 0/3 | **D** (54) |
| mcp-server-time | official reference | 3 | 615 | 205 | 63 | 90% | 0/2 | **B** (70) |
| sequential-thinking | official reference | 1 | 562 | 562 | 59 | 90% | 0/0 | **C** (63) |
| mcp-server-fetch | official reference | 1 | 360 | 360 | 33 | 91% | 0/0 | **B** (72) |
| markitdown-mcp | Microsoft | 1 | 79 | 79 | 18 | 77% | 0/1 | **B** (82) |
| mcp-server-calculator | community | 1 | 63 | 63 | 15 | 76% | 0/1 | **B** (82) |
| server-postgres | official (archived) | 1 | 42 | 42 | 15 | 64% | 0/2 | **C** (64) |

_`saved` = compact signatures of the same tools (what [rule D1](../profile/llm-api-profile.md) asks for). Grades: menu weight 0.45 + hygiene 0.25, renormalized; A >= 85 ... F < 40._

## Not reachable without credentials / extra runtime

These wouldn't even list tools in a clean environment - noted, not scored:

| server | kind | error |
| --- | --- | --- |
| mcp-server-sqlite | pip | `MCPError: Connection closed` |
| mcp-atlassian | pip | `RuntimeError: advertised 0 tools` |

## Cross-check: agent-friend's published grades

[agent-friend](https://github.com/0-co/agent-friend) (MCP-only static linter, 156 checks, 40% correctness / 30% efficiency / 30% quality) published grades for 201 servers (2026-03). On the servers both tools scored:

| server | agent-friend | lap | lap menu tok |
| --- | --- | --- | ---: |
| notion-mcp-server | F (19.8/100); 4,483 tok / 22 tools | F (19) | 21,411 |
| context7 | F (7.5/100) | D (44) | 1,201 |
| server-postgres | 100/100 ("perfect") | C (64) | 42 |

Read: the graders *converge on Notion* (both F, scores within a point) yet *diverge hard on server-postgres* (their "perfect 100" vs our C - one tiny tool, but its 42-token menu hides an inputSchema with no descriptions, which our M-rules charge) and on context7 (D vs F). And even where the letters agree, the token counts don't (Notion: our 21,411 vs their 4,483 - different server versions, tokenizers, and what counts as "the schema"). The lesson is the referee point: **letters are formula artifacts; raw, reproducible token numbers are the measurement.** This leaderboard publishes both, plus the script.

_Caveats: tool listing only (no calls billed or executed); one run per server; a server's menu can differ per version and per advertised capabilities; npm servers ran via `npx -y` (whatever version the registry serves today). Reproduce: `python experiments/mcp_leaderboard.py` - needs `uv` (pip) and Node for the npm rows._
