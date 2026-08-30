# General Game Server and FRust Authority

Creation Engine uses one general-purpose game server. Game-specific rules are supplied by FRust plugins; the server executable provides the authoritative runtime boundary and does not hard-code a particular game.

## Runtime model

- The server owns the authoritative `World`, fixed simulation clock, lifecycle dispatch, and future network/session validation.
- The same FRust plugin contract can load in the editor, game client, or dedicated server.
- `engine_is_server()` is a capability query: it returns `true` only when the plugin is hosted by the dedicated authoritative server, and `false` on clients/editor runs.
- A plugin may use that capability to separate prediction/presentation from authoritative state changes. The client never becomes authoritative merely because it runs the same FRust code.
- Plugins are loaded beside the executable from `plugins/`; a missing required bundled plugin is a server startup error.

## Lifecycle

The server host dispatches `begin play`, fixed-rate `tick`, and `end play` through `EngineFrustHost`. Object behavior plugins use the same lifecycle boundary when attached to scene entities. This keeps simulation rules in FRust while the host owns scheduling and authority.

## Authority rules

FRust host functions are the only route from plugins into Engine state. Each new capability must declare its role policy. Read-only queries may be available to both roles; mutating capabilities must validate server authority before committing replicated state. Network replication, client prediction, reconciliation, and authenticated session input build on this boundary.

## Current implementation and next increments

The dedicated server now constructs an authoritative `EngineFrustHost`, loads the bundled lifecycle and core-node plugins, exposes the server-role capability, and executes plugin ticks. Next work is to add validated network input, replicated state ownership, client prediction/reconciliation, and server plugin packaging for project-specific game rules.
