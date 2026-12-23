# C4 Diagram

Generates C4 Container diagrams (Simon Brown's standard) as editable draw.io files, directly from a conversation.

Describe your system, or run `/c4-diagram` in Claude Code. The skill lays out people, applications, databases and external systems in layers, labels every connection with an action and a protocol, adds a legend, and saves a `.drawio` file you can open and edit in [draw.io](https://app.diagrams.net/).

## What is inside

One skill: written instructions and XML templates. There are no scripts, hooks or MCP servers. The plugin does not collect data or send it anywhere.

## Limits

Only Container diagrams (level 2 of the C4 model) are supported. Context, Component and Code diagrams are not.

Installation steps and an example are in the [project repository](https://github.com/aleksnikolaev/c4-diagram-skill).

## License

MIT
