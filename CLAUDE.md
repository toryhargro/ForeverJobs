# ForeverJobs - Claude Code Setup

## Installed Plugins

| Plugin | Marketplace | Description |
|--------|------------|-------------|
| superpowers | claude-plugins-official | Complete dev methodology, 7-phase workflow |
| frontend-design | claude-plugins-official | UI design skill, anti-AI-slop aesthetics |
| codex | openai-codex | OpenAI Codex review and delegation from Claude Code |
| financial-analysis | claude-for-financial-services | IB, equity research, PE, wealth management |
| commercial-legal | claude-for-legal | Legal workflows across practice areas |
| marketing-skills | marketingskills | CRO, copywriting, SEO, analytics, growth |
| marketing-skills | claude-code-skills | 313+ skills across platforms |
| notebooklm | claude-code-skills | Research and playbook queries |
| caveman | claude-code-skills | Token reduction, concise output |
| claude-seo | agricidaniel-seo | GEO-first SEO, 25 sub-skills |

## Installed Skills (via ~/.claude/skills/)

| Skill | Source | Description |
|-------|--------|-------------|
| gstack | garrytan/gstack | 23 specialist tools, virtual dev team |
| hyperframes | heygen-com/hyperframes | Write HTML, render video |
| ai-second-brain | charlie947/ai-second-brain | Karpathy-style wiki from AI history |
| humanizer | blader/humanizer | Strips AI writing tells from drafts |
| antfu-skills | antfu/skills | Vue and Vite core team skills |
| social-media-skills | charlie947/social-media-skills | Content OS for posts, reels, captions |

## Configured MCP Servers

| Server | Type | URL/Command |
|--------|------|-------------|
| granola | HTTP | https://mcp.granola.ai/mcp |
| notion | HTTP | https://mcp.notion.com/mcp |
| higgsfield | HTTP | https://mcp.higgsfield.ai/mcp |
| zapier | HTTP | https://actions.zapier.com/mcp |
| kondo | HTTP | https://relay.trykondo.com/mcp |
| slack | stdio | npx -y @modelcontextprotocol/server-slack |
| perplexity | stdio | npx -y @perplexity-ai/mcp-server |
| agent-browser | stdio | npx -y agent-browser-mcp |

## Authentication Required

Most MCP servers and some plugin connectors require authentication. Run `/mcp` in Claude Code to authenticate each server with your accounts:

- **Granola** - Granola account (meeting notes)
- **Notion** - Notion workspace OAuth
- **Higgsfield** - Higgsfield account (video generation)
- **Zapier** - Zapier MCP URL from mcp.zapier.com
- **Kondo** - Kondo Business tier + browser extension
- **Slack** - Set SLACK_BOT_TOKEN and SLACK_TEAM_ID env vars
- **Perplexity** - Set PERPLEXITY_API_KEY env var
- **Codex** - ChatGPT subscription or OpenAI API key
