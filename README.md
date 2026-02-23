# Vibecommerce Skills Pack

Skills and agents for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — SEO automation, agent building, and skill creation.

## Skills

### SEO

| Skill | Command | What it does |
|-------|---------|-------------|
| **SEO Audit** | `/seo-audit` | Full SEO + AEO audit with scored report, Schema.org markup, technical checks |
| **SEO Content** | `/seo-content` | Keyword research, content briefs, editorial plans, SERP analysis |
| **SEO Positions** | `/seo-positions` | Position monitoring in Google & Yandex, ranking history |
| **SEO Research** | `/seo-research` | Competitor keyword research with clustering and content analysis |
| **_seo-shared** | _(internal)_ | Shared references: locales, Schema.org patterns, AEO checklist, MCP integration |

### Agents & Creators

| Skill | Command | What it does |
|-------|---------|-------------|
| **Agent Creator** | `/agent-creator` | Design multi-agent systems with Claude Agent SDK (Python/TypeScript) |
| **Skill Creator** | `/skill-creator` | Guide for creating new Claude Code skills |

## Installation

### Option 1: Add as skill directory

```bash
# Clone into your project
git clone https://github.com/vibe-commerce/vibecommerce-skills-pack.git .claude/skills-pack

# Or add as git submodule
git submodule add https://github.com/vibe-commerce/vibecommerce-skills-pack.git .claude/skills-pack
```

Then add the skills path to your project's `.claude/settings.json`:

```json
{
  "skills": [".claude/skills-pack/.claude/skills"]
}
```

### Option 2: Copy specific skills

Copy only the skills you need into your `.claude/skills/` directory:

```bash
cp -R vibecommerce-skills-pack/.claude/skills/seo-audit .claude/skills/
cp -R vibecommerce-skills-pack/.claude/skills/_seo-shared .claude/skills/  # required for SEO skills
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- No paid API keys required — all SEO skills work with free web search
- Optional: Ahrefs/Semrush MCP servers for richer data
- Optional: DataForSEO API key for `seo-research`
- Optional: Yandex XML API for `seo-positions`

## Structure

```
.claude/skills/
├── _seo-shared/        # Shared SEO references (locales, schema, AEO)
├── seo-audit/          # SEO + AEO audit
├── seo-content/        # Keyword research & content optimization
├── seo-positions/      # Position monitoring
├── seo-research/       # Competitor research & keyword clustering
├── agent-creator/      # Multi-agent system builder
└── skill-creator/      # Skill creation guide
```

## License

Apache License 2.0 — see [LICENSE](LICENSE)

## Author

[Vadim Bakanov](https://github.com/vibe-commerce) / VIBE-COMMERCE
