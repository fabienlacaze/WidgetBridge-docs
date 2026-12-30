# How it works

## The parts

```mermaid
flowchart LR
    subgraph Outside[Outside Unreal]
        A[AI assistant] --> M[MCP server, Python]
        S[Your script]
    end
    subgraph Folder["Saved/WidgetBridge"]
        Q[widget_request.json]
        R[widget_response.json]
    end
    subgraph Editor[Unreal Editor]
        W[WidgetBridge]
        C["Creates, reads and edits widget trees"]
        O["Widget blueprints"]
    end
    M --> Q
    S --> Q
    Q --> W
    W --> C --> O
    W --> R
    R --> M
    R --> S
```

The plugin is an editor module in C++. The MCP server is a small Python program that turns the calls of an assistant into the same JSON files that
your scripts can write: both ways give the same results.

## One request

```mermaid
sequenceDiagram
    participant Y as Script or MCP server
    participant F as Saved folder
    participant P as WidgetBridge
    participant E as Unreal Editor
    Y->>F: write widget_request.json
    P->>F: checks every 1.5 s
    P->>F: read the request, write widget_ack.json
    P->>E: run the command
    E-->>P: result or error
    P->>F: write widget_response.json
    P->>F: delete the request
    Y->>F: read the answer with the same id
```

## What can happen

```mermaid
flowchart TD
    A[Request] --> B{Valid JSON and known command?}
    B -- no --> X[status: error]
    B -- yes --> D{Arguments and asset found?}
    D -- no --> X
    D -- yes --> E[Command runs]
    E --> F{Success?}
    F -- no --> X
    F -- yes --> G[status: ok]
```

## Commands by family

```mermaid
mindmap
  root((WidgetBridge))
    Widget blueprint assets
      create_widget
      delete_widget
      duplicate_asset
      create_child_widget_blueprint
      reparent_blueprint
      compile
      save
      list_widgets
      list_widget_classes
    Reading a widget tree
      get_widget
      get_widget_properties
      list_named_widgets
      get_widget_class_info
    Editing a widget tree
      set_root
      add_child
      batch_create_widgets
      remove_child
      delete_widgets_by_name
      rename_widget
      reparent
      wrap_widget
    Properties and layout
      set_property
      set_widget_property
      set_slot_property
      copy_widget_style
      copy_slot_properties
      set_default_value
      set_enum_property
    Named slots
      replace_children_with_named_slot
      copy_widgets_into_named_slot
    Plugin
      get_version
```

## Good to know

- Changes are not saved automatically, except by the commands that say so. Call `save`.
- The console commands work without any JSON file: see [Commands](Commands.md#console-commands).
