# AI Agent Skills

47 agent skills collected from the 10 GitHub repos in the TikTok video
["These 10 GitHub repos make any AI model insanely good"](https://www.tiktok.com/@morenick.saraev/video/7713910020580183318)
by [@morenick.saraev](https://www.tiktok.com/@morenick.saraev).
Each skill is a folder with a `SKILL.md` file, in the Agent Skills format.

## Install

Copy the skill folders you want into your agent's skills directory
(Claude Code: `~/.claude/skills/`, OpenCode and others: their skills dir).
Each folder is self-contained — the Superpowers skills cross-reference
each other, so copy all 15 of those together.

## What's inside

### Superpowers — 15 skills (from obra/superpowers)
brainstorming, diagnosing-superpowers, dispatching-parallel-agents,
executing-plans, finishing-a-development-branch, receiving-code-review,
requesting-code-review, subagent-driven-development, systematic-debugging,
test-driven-development, using-git-worktrees, using-superpowers,
verification-before-completion, writing-plans, writing-skills.
A development methodology: brainstorm before building, write a plan,
test first, verify before finishing.

### Anthropic official skills — 19 skills (from anthropics/skills)
academy-guide, algorithmic-art, anthropic-canvas-design, brand-guidelines,
claude-api, discernment-nudge, doc-coauthoring, docx, frontend-design,
internal-comms, mcp-builder, pdf, pptx, skill-creator, slack-gif-creator,
theme-factory, web-artifacts-builder, webapp-testing, xlsx.
Document work (PDF, Word, Excel, PowerPoint), artifacts, and skill building.
`anthropic-canvas-design` is the official canvas-design skill, renamed
to avoid clashing with a different skill of the same name.

### Karpathy guidelines — 1 skill
karpathy-guidelines (from multica-ai/andrej-karpathy-skills).
One `CLAUDE.md` of behavioral rules derived from Andrej Karpathy's
observations on LLM coding mistakes: think first, keep it simple,
change only what has to change. The source `CLAUDE.md` and `EXAMPLES.md`
are included inside the skill folder.

### Mem0 — 6 skills (from mem0ai/mem0)
mem0-remember, mem0-search, mem0-forget, mem0-pause, mem0-resume,
mem0-status. Persistent memory across sessions.
These are the skill wrappers — the memory layer itself is not included
and needs `pip install mem0ai` plus a configured LLM/vector store.

### Browser Use — 6 skills (from browser-use/browser-use)
browser-use, cloud, open-source, qa, remote-browser, x402.
Real browser control for an agent. Needs the `browser-use` CLI
installed (`uv tool install browser-use`).

## Not skills — the other repos from the video

These five were in the video but contain no installable skill files.
They are tools, frameworks, or references, listed here so the set is
complete. See the video for what each one does.

- **karpathy/llm-council** — a full council app (backend + frontend)
  where several models answer, grade each other blind, and a chairman
  writes the final answer. Needs API keys for several models.
- **modelcontextprotocol/servers** — MCP reference servers (filesystem,
  git, and more), run via npx.
- **stanfordnlp/dspy** — framework for programming language models,
  not prompting them. `pip install dspy`.
- **dair-ai/Prompt-Engineering-Guide** — guides, papers, and notebooks
  on prompt engineering. Reference reading.
- **agentskills/agentskills** — the Agent Skills specification itself.

## Sources

- https://github.com/obra/superpowers
- https://github.com/multica-ai/andrej-karpathy-skills
  (the video names forrestchang/andrej-karpathy-skills — that path
  moved here)
- https://github.com/anthropics/skills
- https://github.com/mem0ai/mem0
- https://github.com/browser-use/browser-use
- https://github.com/karpathy/llm-council
- https://github.com/modelcontextprotocol/servers
- https://github.com/stanfordnlp/dspy
- https://github.com/dair-ai/Prompt-Engineering-Guide
- https://github.com/agentskills/agentskills

## License

Each skill keeps its original license and attribution from its source
repository. This pack only collects them in one place.
