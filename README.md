# Suited for AI agents

**Give your AI the ability to apply for jobs properly.** One connection, and Claude, ChatGPT, Cursor, or any agent can build a tailored CV, cover letter, and form answers for the job on your screen - graded by a simulated hiring panel before you send anything.

![MCP](https://img.shields.io/badge/MCP-com.suitedforit%2Fsuited-b3421f) ![registry](https://img.shields.io/badge/official_MCP_registry-listed-2e6b47) ![skill](https://img.shields.io/badge/agent_skill-included-20201c)

![Agent chat](assets/agent-chat.png)

## The 60-second setup

1. Get an API key: [suitedforit.com](https://suitedforit.com) → **Agents** → Create key (first 3 applications free, no card)
2. Pick your connection:

### The skill (any agent, zero config)
Drop [`skill/suited-job-applications`](skill/suited-job-applications/SKILL.md) into your agent - `~/.claude/skills/` for Claude Code, upload to claude.ai, or paste into ChatGPT's instructions. It teaches the whole workflow and asks for your key. Signed-in users get a [personalized copy](https://suitedforit.com) with the key already inside.

### MCP (Claude Code)
```bash
claude mcp add --transport http suited https://suitedforit.com/mcp \
  --header "Authorization: Bearer sk_suited_..."
```

### MCP (claude.ai web/desktop/mobile)
Settings → Connectors → Add custom connector → URL `https://suitedforit.com/mcp` → Request headers → `Authorization: Bearer sk_suited_...`

### Plain HTTPS (ChatGPT and friends)
No MCP support? [The REST API](examples/rest-api.md) works from anything that can make a web request.

## What your agent can do

| Tool | Purpose |
|---|---|
| `list_facts` / `add_facts` | The user's career facts - the only raw material applications are built from |
| `generate_application` | Tailored CV + cover letter + form answers for one vacancy, graded by a mock recruiter, hiring manager and fact-checker |
| `get_documents` | Rendered, ATS-checked PDF links (US Letter resume / EU A4 CV, in the posting's language) |
| `list_applications` / `get_application` | The user's pipeline |

![Graded package](assets/graded-package.png)

## The rules the skill enforces

- **Never invents.** Every claim traces to a fact the user could defend in an interview - the fact-checker is the interview safety net.
- **Asks before spending.** A generation consumes one of the user's applications.
- **Reports grades honestly.** A 74 is a real stretch and gets called one.
- **Uses the rendered PDFs.** Agents that rebuild documents from JSON produce strictly worse output.
- **The user hits send.** Autonomy ends at the send button, by design.

## Links

- Product: [suitedforit.com](https://suitedforit.com) - an interview in your first month, or your money back
- Docs: [suitedforit.com/docs/mcp](https://suitedforit.com/docs/mcp)
- Official MCP Registry: `com.suitedforit/suited` · [Smithery](https://smithery.ai/servers/suited/suited)
- Sister repo: [ats-cv-render](https://github.com/bf6shorts-boop/ats-cv-render) - our open-source ATS-safe CV renderer

MIT © Suited
