<div align="center">
  <h1>⚡ Agent Skills</h1>
  <p>
    <strong>Battle-tested AI coding agent skills & configurations</strong>
  </p>
  <p>
    Drop-in skills to turn any AI coding agent into a senior engineer, architect, debugger, security expert, and more.
  </p>
  <p>
    <img src="https://img.shields.io/badge/Claude%20Code-ready-blue?style=flat-square" alt="Claude Code">
    <img src="https://img.shields.io/badge/Codex-ready-blue?style=flat-square" alt="Codex">
    <img src="https://img.shields.io/badge/Cursor-ready-blue?style=flat-square" alt="Cursor">
    <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License">
  </p>
</div>

---

## 📦 What's Inside

A collection of **production-proven skills** for AI coding agents. Each skill encodes a specific persona, expertise, or workflow — drop them into `.claude/skills/` and level up your agent instantly.

| Skill | Description |
|-------|-------------|
| 🧠 **Senior Engineer** | Full-stack engineering excellence with best practices |
| 🏗️ **Code Architect** | System design, patterns, and scalability-first thinking |
| 🔍 **Debug Detective** | Systematic bug hunting and root cause analysis |
| 🛡️ **Security Guard** | OWASP-aware security review and hardening |
| ⚡ **Perf Optimizer** | Performance profiling, optimization, and bottleneck hunting |
| 🧪 **Test Zealot** | Comprehensive testing strategies (unit, integration, e2e) |
| 📖 **Docs Writer** | Clear, structured, user-first documentation |
| 🔄 **Code Reviewer** | Rigorous PR review with actionable feedback |

## 🚀 Quick Start

```bash
# Clone it
git clone https://github.com/XunowID/agent-skills.git

# Copy what you need
cp -r agent-skills/.claude/skills/* your-project/.claude/skills/

# Or copy the master config
cp agent-skills/CLAUDE.md your-project/CLAUDE.md
```

### Use one skill

```
> In this session, act as a Security Guard.
> @security-guard review this code for vulnerabilities
```

### Use multiple skills

The `CLAUDE.md` in this repo shows how to compose skills together. Copy it and customize.

## 🛠️ How Skills Work

Each skill is a markdown file in `.claude/skills/` with:

```markdown
# skill: <name>
**Role:** <persona>
**Expertise:** <areas>

## Behavior
- <specific instruction>
- <specific instruction>

## Rules
- <hard rule>
- <hard rule>

## Checklist
- [ ] <check item>
- [ ] <check item>
```

Agents read these files on startup and adjust their behavior accordingly.

## 📁 Structure

```
📁 agent-skills/
├── 📄 CLAUDE.md              ← Master agent configuration
├── 📄 README.md              ← You're here
├── 📄 LICENSE                ← MIT
├── 📁 .claude/
│   └── 📁 skills/
│       ├── 📄 senior-engineer.md
│       ├── 📄 code-architect.md
│       ├── 📄 debug-detective.md
│       ├── 📄 security-guard.md
│       ├── 📄 perf-optimizer.md
│       ├── 📄 test-zealot.md
│       ├── 📄 docs-writer.md
│       └── 📄 code-reviewer.md
└── 📁 examples/
    └── ...
```

## 🔄 Compatible With

- **Claude Code** — Full support via `.claude/skills/`
- **Codex CLI** — Import as instructions
- **Cursor** — Add to `.cursorrules`
- **OpenCode / OpenClaw** — Direct import
- **Gemini CLI** — Adaptable format
- **Any agent that reads markdown** — Skills are plain text

## 🧩 Creating Your Own

```bash
# Create a skill
touch .claude/skills/your-skill.md
```

Use the existing skills as templates. Keep each skill focused on one persona.

## 📜 License

MIT — use freely, share widely.

---

<div align="center">
  <sub>⭐ Star if you find this useful!</sub>
</div>
