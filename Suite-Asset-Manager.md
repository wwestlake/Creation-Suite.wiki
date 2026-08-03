# Suite Asset Manager

Status: **requirements captured, nothing built yet.**

## What it is

A shared, suite-level tool for managing assets across the whole Creation Suite. Not app-local, not a per-app panel — a standalone tool that lives at the suite level, the same way the Suite Project Manager does.

## Window

- Opens as its own full window, not an embedded panel: min/max/close buttons, like a real app.
- Has a logo and a header, like any suite app.
- No login/account UI needed in this tool.

## Tabs

### 1. File Explorer (first tab, first thing to build)

Classic three-pane layout:

- Tree view
- File list view
- Details pane for metadata

Special files (code files in particular) are only openable/usable from this view if they can be compiled and run by the specific app that is currently viewing them. Compatibility is checked per viewing app, not assumed globally.

### 2. Asset Store (lagdaemon.com)

Placeholder tab for now. Real implementation is a later TODO. Reserve the tab/space in the UI so the shape is right when this gets built.

### 3. Shared Suite Assets

Lists assets that live in the shared suite VFS and are visible/usable by whichever app understands them. This is the "any app that understands and can see the asset can use it" tab.

More tabs may be added later; this is the starting set.

## Sharing model (already designed, not yet built — see [[Suite-Shared-Project-Model]] concept below)

- Making an asset "shared" indexes it into the top-level suite VFS. It is **not moved or copied** — indexing is a catalog operation, the file stays where its owning project/container put it.
- When an app wants a shared asset, it opens the VFS and reads it directly — the normal path.
- If the VFS/container is currently locked by another process (single-writer arbitration), the requesting app does **not** wait or fail — it sends an IPC request to the owning process instead and gets the asset back through that channel.
- This matches the existing, documented-but-unimplemented design in `docs/architecture/Suite-Shared-Project-Model.md`: assets belong to one shared project model, apps are viewers/editors onto it, and cross-process coordination for a locked container happens over IPC rather than direct file access.
- The IPC transport for this already has a reserved home: `SuiteProcessRegistry` (`shared/Interop`) tracks live suite processes and already reserves `oscPort`/`pipeName` fields for exactly this kind of inter-process channel. Nothing currently uses them.

## Relationship to the existing Suite Project Manager

The existing `SuiteProjectBrowserPanel` (`shared/UI`) + `ProjectRegistry` (`shared/Interop`) is the real, working list+detail component in the suite today — it lists and opens **projects** across apps (search, app-domain filter, detail pane with Open/Rename/Clone/Delete). The Suite Asset Manager is the asset-level counterpart to this, and should share its home/shell rather than being built as something unrelated: "this project manager is where we do all of this."

## Explicitly not decided yet

- Exact IPC protocol/message shape for the locked-container handoff.
- How compatibility checking ("can this app compile/run this code file") is determined per app.
- Final list of tabs beyond the three above.
