# WidgetBridge documentation

WidgetBridge is an editor plugin for Unreal Engine 5.7 (Windows) for UMG widget blueprints. It creates a widget blueprint from
a C++ `UUserWidget` class (one widget per `BindWidget` property), keeps the two in sync, and lets an external program read and
edit widget trees through JSON files.

| Page | Content |
|---|---|
| [Use with an AI assistant](AI-Assistants.md) | connect Claude Code, Claude Desktop, Cursor or Codex through the MCP server |
| [Getting Started](Getting-Started.md) | install, the console commands, a small Python client |
| [How it works](How-It-Works.md) | diagrams: parts, exchange, errors, command families |
| [Protocol](Protocol.md) | files, exchange, paths and value format |
| [Commands](Commands.md) | 31 JSON commands with arguments and examples, 13 console commands |
| [Using several Bridges](Several-Bridges.md) | working alongside EditorBridge, MaterialBridge... |
| [Troubleshooting](Troubleshooting.md) | common problems and questions |
