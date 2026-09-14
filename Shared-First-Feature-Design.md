# Shared-First Feature Design

Creation Suite features should be designed with a systems-engineering mindset, not just an app-by-app mindset.

Before adding a new feature, ask:

1. Is this feature app-specific, or would it be useful elsewhere in the suite?
2. If it would be useful elsewhere, what part is truly shared and what part is domain-specific?
3. What flexibility is required so the shared version is actually reusable?
4. Where should it live: app code, shared library, suite service, or suite-level contract?
5. Does it touch shared concerns such as VFS, assets, FRust, AI/BYOK, transport, control surfaces, interop, or licensing?

## Design Rule

Whenever a feature may be useful in more than one Creation app, we should pause and evaluate it as a suite capability first.

That does **not** mean everything must become generic immediately.

It **does** mean we should decide deliberately:

- what should stay local
- what should move to shared code
- what needs configuration points
- what needs policy gates per app

## Practical Questions

For every substantial feature, capture the answers to these:

- Who else might use this?
- Why would they use it?
- What would need to vary between apps?
- What assumptions would break reuse?
- Is the UI shared, the data shared, the behavior shared, or only the concept shared?
- Does the feature create a new suite contract?

## Shared Candidates

Features are strong shared candidates when they involve:

- shell UI used across apps
- suite settings and account management
- AI provider and BYOK management
- FRust language/runtime behavior
- node graph infrastructure
- shared asset identity, versioning, and storage
- transport/control-surface behavior patterns
- import/export and interop rules

## App-Local Candidates

Features should remain app-local when they are tightly bound to:

- one domain workflow
- one editor's interaction model
- one app's rendering or playback pipeline
- one app's unique intrinsic set or capability policy

Even then, the implementation should still avoid hard-coding assumptions that would block future extraction if the feature later proves useful elsewhere.

## Goal

The suite should evolve as a coherent system of systems.

We are not just building four separate applications. We are building:

- shared foundations
- app-specific domains
- stable contracts between them

The standing question is:

**Would this feature be useful elsewhere, and if so, what is the right shared shape for it?**
