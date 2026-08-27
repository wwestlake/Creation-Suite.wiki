# Creation Developer

Creation Developer is the Creation Suite environment for developing FRust-based
Suite plugins. It is a Suite application, not a separate local-project editor:
its work is attached to the Suite project currently open in the shared header.

## Project context

The header's **Project** control opens the shared Project Manager. Selecting a
project opens it for Creation Developer and the header changes to
`Project: <name>`. That project is the current VFS context for plugin work.

Creation Developer may restore the last project it opened, but the shared
project session is authoritative. If the header says `Project: None`, open a
project before creating or managing plugin pods.

## Three terminals, three jobs

Creation Developer intentionally provides separate terminal types:

- **OS Terminal** runs PowerShell against the local machine. Commands here are
  normal host operating-system commands.
- **FRust Terminal** is the `fr->` REPL for evaluating FRust expressions and
  code.
- **Frate VFS Terminal** is the `frate>` terminal for Suite plugin-pod work in
  the active project's VFS workspace.

Keeping these jobs separate is important. A Frate command should create or
inspect content in the selected Suite project, rather than unexpectedly create
or modify a host-filesystem project.

## Creating a plugin pod

Open a Suite project, select the **Frate Terminal**, and create a pod:

```text
frate> new pod my_plugin
Created suite plugin pod 'my_plugin' in VFS project 'My Project'.
```

Use `new pod my_plugin --for engine` to target a specific Suite application.
The currently supported targets are `suite`, `station`, `engine`, `movie`,
`live`, `texture`, `modeler`, and `developer`.

The Frate VFS Terminal also provides `help`, `pwd`, `ls`, `cd`, and `clear` for
working within the current project workspace. Plugin metadata and FRust source
are stored in the project VFS; generated material is kept separately from
source.

## Current status

The shared shell, project context, terminal behavior, and VFS-backed plugin-pod
scaffolding are operational. The richer pod manager, source-tree editor, and
visual plugin workspace are the next layers of the application.
