# OpenClaw Skills 🎯

Production-ready skills for OpenClaw and Claude Code agents.

## Installation

```bash
# Clone this repository
git clone https://github.com/553226713/openclaw-skills.git

# Copy skills to your OpenClaw skills directory
cp -r skills/* ~/.agents/skills/
```

## Available Skills

### 🔧 Development

| Skill | Description |
|-------|-------------|
| [api-design](./skills/api-design) | REST/GraphQL API design patterns |
| [code-review](./skills/code-review) | Multi-agent code review coordination |
| [refactoring](./skills/safe-refactoring) | Safe code refactoring patterns |
| [testing](./skills/testing) | Test writing and debugging |

### 📊 Productivity

| Skill | Description |
|-------|-------------|
| [project-management](./skills/project-management) | Task tracking and milestone management |
| [research](./skills/research) | Web research and information gathering |
| [writing](./skills/technical-writing) | Technical documentation |

### 🎨 Creative

| Skill | Description |
|-------|-------------|
| [storytelling](./skills/storytelling) | Narrative creation and storytelling |
| [presentation](./skills/presentation) | Slide creation and presentation prep |

## Usage

Each skill directory contains:
- `SKILL.md` - Skill definition and instructions
- `prompts/` - Example prompts
- `examples/` - Usage examples

## Contributing

Submit PRs to add new skills!

## License

MIT
