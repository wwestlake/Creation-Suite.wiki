# Suite Hotkey Registry

Status: **requirements captured, nothing built yet.**

## What it is

A shared, suite-level system for registering, discovering, and rebinding keyboard shortcuts across every Creation Suite app. Not app-local — a shared registry and a shared edit UI, the same "shared-first" treatment as suite settings, AI/BYOK accounts, and the asset manager.

## The problem

Today hotkeys are ad hoc, defined independently per app/per tool. There is no central registry, no consistent way for a user to discover what is bound, and no shared UI to rebind anything.

## Registration model

- Tools (apps, or specific features/panels within an app) register the hotkeys they use, for specific purposes, with the suite-level registry.
- Registration is by *purpose*, not just a raw key combo — a tool declares "I have an action for purpose X," and the registry is where that purpose gets an actual key binding.
- Different apps/tools can each use a registered purpose in their own way; the registry is the shared source of truth for what's bound, not a rule that every app must use a purpose identically.

## Discoverability

- The user should be able to see what hotkeys are available/bound directly inside each app, via some UI indication that reads from the shared registry — not hardcoded tooltip/menu text duplicated per app.

## Hotkey Edit page

- A dedicated page/panel (suite-level) where the user can view and change hotkey bindings.
- The hotkey spec format supports combining modifiers — Ctrl, Alt, Shift, etc.
- A "meta key" concept (example given: Escape) may act as a leader/prefix key, unlocking an extended/secondary set of hotkeys reachable only after pressing it first.

## Explicitly not decided yet

- Exact data model for a registered hotkey "purpose."
- Whether bindings are global (one physical key = one action everywhere) or per-app, with the registry only providing the shared mechanism/UI.
- The full meta-key/leader-key chord design (how many levels, how it's discoverable, conflict handling).
- Where this lives in code (`shared/UI` vs. a new shared module, alongside `shared/Interop`'s existing suite-process registry pattern).

## Related

- [[Shared-First-Feature-Design]]
