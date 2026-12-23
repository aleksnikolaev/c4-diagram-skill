# C4 Diagram Skill for Claude Code and Codex

Generate [C4 Container diagrams](https://c4model.com/) (Simon Brown's standard) as editable `.drawio` files directly from a Claude Code or Codex conversation.

## What It Does

- Generates **C4 Container-level** architecture diagrams
- Outputs **editable .drawio XML** (opens in [draw.io](https://app.diagrams.net/) desktop or web)
- Follows the official C4 color scheme and notation
- Strict **layered layout**: Person → System Boundary → External Systems
- Every element gets **explicit coordinates** (no auto-layout drift)
- **Legend included** on every diagram
- Solid arrows = synchronous, dashed = asynchronous

## Example

Ask Claude Code:

```
/c4-diagram

Draw a C4 container diagram for a warehouse system: a storekeeper
with a barcode scanner app, a manager with a web dashboard,
an inventory API, a PostgreSQL database, a RabbitMQ queue,
and an external ERP.
```

Claude generates a `.drawio` file you can open and edit in [draw.io](https://app.diagrams.net/):

![Warehouse System — C4 Container Diagram](examples/warehouse-example.png)

*Real output for this description, not edited by hand. Open the [source file](examples/warehouse-example.drawio) in draw.io.*

## Installation

### Claude Code — install from the plugin directory (recommended)

In a terminal:

```bash
claude plugin install c4-diagram@anthropic-plugin-directory
```

In the Claude app, sign in, open the [C4 Diagram page](https://claude.ai/customize/plugins/id/accf9092-d43d-44b6-9a5e-9fe4cec7533b%40anthropic-plugin-directory?via=directory) and select **Add**.

If the plugin is not found, update Claude Code or install from GitHub as described below. One install is enough: if you already have the plugin from GitHub, keep it.

### Claude Code — install from GitHub

Type these inside Claude Code:

```
/plugin marketplace add aleksnikolaev/c4-diagram-skill
/plugin install c4-diagram@c4-diagram-skill
```

The `owner/repo` shorthand clones over SSH. If you don't have SSH keys set up on GitHub, use the full HTTPS URL instead:

```
/plugin marketplace add https://github.com/aleksnikolaev/c4-diagram-skill.git
```

To update later, run both commands in a terminal, then start a new session:

```bash
claude plugin marketplace update c4-diagram-skill
claude plugin update c4-diagram@c4-diagram-skill
```

### Codex — install as a plugin

Codex reads the same plugin files, no separate version needed. In a terminal:

```bash
codex plugin marketplace add aleksnikolaev/c4-diagram-skill
codex plugin add c4-diagram@c4-diagram-skill
```

Start a new session, then type `$` and pick `c4-diagram`, or just describe your system.

### Claude Code — copy the skill by hand

The skill lives in `plugins/c4-diagram/skills/c4-diagram/`. Copy **that directory**, not the repository root — `SKILL.md` has to sit directly inside the skill folder.

Personal install, available in all your projects:

```bash
git clone https://github.com/aleksnikolaev/c4-diagram-skill.git
mkdir -p ~/.claude/skills
cp -r c4-diagram-skill/plugins/c4-diagram/skills/c4-diagram ~/.claude/skills/c4-diagram
```

Single project only:

```bash
git clone https://github.com/aleksnikolaev/c4-diagram-skill.git
mkdir -p .claude/skills
cp -r c4-diagram-skill/plugins/c4-diagram/skills/c4-diagram .claude/skills/c4-diagram
```

Either way you should end up with `SKILL.md` at `~/.claude/skills/c4-diagram/SKILL.md` (or `.claude/skills/c4-diagram/SKILL.md`).

### Using it

Run `/c4-diagram` in Claude Code or pick `c4-diagram` after `$` in Codex. You can also just describe your system: the skill loads on its own when a diagram would help.

## File Structure

```
c4-diagram-skill/
├── .claude-plugin/
│   └── marketplace.json                # Marketplace catalog entry
├── plugins/
│   └── c4-diagram/                     # The plugin: everything that gets installed
│       ├── .claude-plugin/
│       │   ├── plugin.json             # Plugin manifest
│       │   └── icon.png
│       ├── skills/
│       │   └── c4-diagram/
│       │       ├── SKILL.md            # Main skill definition
│       │       └── references/
│       │           ├── element-templates.md    # XML templates for each C4 element
│       │           ├── drawio-template.md      # Base .drawio file structure
│       │           └── legend-template.md      # Legend XML template
│       ├── LICENSE
│       └── README.md
├── examples/
│   ├── ecommerce-example.drawio        # Example built from the templates
│   ├── warehouse-example.drawio        # Example output
│   └── warehouse-example.png           # Rendered example
├── LICENSE
├── PRIVACY.md
└── README.md
```

## C4 Elements Supported

| Element | Color | Shape | When to Use |
|---------|-------|-------|-------------|
| Person | `#08427B` | Stickman | Users, actors, roles |
| Container | `#438DD5` | Rounded rect | Apps, services, APIs |
| Database | `#438DD5` | Cylinder | Any data store |
| External System | `#999999` | Rounded rect | Third-party services |
| System Boundary | transparent | Dashed rect | Groups your containers |

## Connection Types

| Style | Meaning | Example |
|-------|---------|---------|
| Solid arrow | Synchronous call | `Makes API calls [REST/JSON]` |
| Dashed arrow | Asynchronous flow | `Publishes events [AMQP]` |

Every connection is labeled with an action and protocol.

## Why .drawio?

- **Editable**: modify the diagram after generation (move elements, change labels, add notes)
- **Universal**: opens in draw.io desktop (free), web app, VS Code extension, Confluence, Notion
- **Version control friendly**: XML diffs are readable
- **Export**: PNG, SVG, PDF from draw.io with one click

## C4 Model Reference

This skill generates **Container diagrams** (Level 2 in the C4 model):

| Level | What It Shows | This Skill |
|-------|--------------|------------|
| 1. Context | System + users + external systems | No |
| **2. Container** | **Containers + technologies + communication** | **Yes** |
| 3. Component | Components inside a container | No |
| 4. Code | Classes / modules | No |

For the full C4 model specification, see [c4model.com](https://c4model.com/).

## Author

Built by Alex Nik, NIKSOFT. I design and document system architecture for logistics and operations software.
Available for short paid architecture work: nicholaev@gmail.com

## Disclaimer

Diagrams are generated by AI. Check them before you rely on them.

This is an independent project. It is not affiliated with or endorsed by Anthropic, OpenAI, draw.io, or Simon Brown, the author of the C4 model. Product names and trademarks belong to their owners and are used only to describe compatibility and examples.

## License

MIT
