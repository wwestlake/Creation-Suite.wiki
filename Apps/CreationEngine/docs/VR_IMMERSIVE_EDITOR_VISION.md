# VR Immersive Editor & Living-World Design Vision

**Status:** Vision / design capture -- not yet implemented. Source:
`VR_Immersive_Editor_Spec.docx` (2026-09-02) plus a design conversation
on 2026-09-03 that extended and in places corrected it. Treat this the
way the suite's architecture overview treats an open design space, not
a settled product or a committed roadmap.

## 1. Core Philosophy: No Edit Mode, Just a Privileged Player

There is no "Edit mode" as a distinct engine state. The game is always
running -- one continuously live world. The designer is a character in
that world with elevated privileges (manipulate anything, open dev
panels, read/write FRust, fly/no-clip) rather than the constraints an
ordinary player has. A start screen or menu is something the *game*
defines as content (a scene a normal-privilege player walks into via
existing scene-transition logic), not an engine mode.

**One avatar, two front-ends.** You're the same privileged character
whether you're looking at the world through the docked 2D desktop
viewport with a mouse, or through a VR headset with hand controllers.
2D and VR are two embodiments/input surfaces onto the same live session,
not two separate products that happen to coexist.

**Play-testing is a privilege toggle in place, not a spawn or a
teleport.** You're standing wherever you are as the privileged avatar --
say, next to a well you just built -- and you hit a button to become the
player right there: same position, player constraints instead of editor
privileges. Hit it again, you're back to editor, still standing in the
same spot. Most testing is "does this specific thing work," not
replaying the game from the start to reach it. A "play from the actual
start of the game" is presumably still a real, separate, occasionally-
useful action for testing the whole flow end to end -- it is not the
default loop.

One real detail this raises, not yet resolved: if you're flying above
the well inspecting it when you hit Play, the player body can't just
start there with gravity on -- it needs some sane rule (most likely:
raycast down to the nearest valid ground) rather than free-falling from
wherever the camera happened to be.

## 2. Governing Principles

Three principles are meant to govern every future tool/object decision
in this system, the way a named architectural pattern should -- not
one-off behaviors:

- **Scale-to-Hand.** Whatever you're interacting with resizes to
  whatever is comfortable for that interaction. A small prop stays real
  scale (already hand-sized). A large structure shrinks to hand-holdable
  size on grab so you can carry and place building-scale objects without
  being building-scale yourself. A tool like the text keyboard is
  belt-sized until it touches a text field, then grows to full usable
  size. Refined in discussion: this is not purely automatic -- it's a
  **settings preference**, "Auto-shrink large objects when picked up."
  On: grab auto-shrinks, a re-enlarge button restores full size while
  still held. Off: shrink/enlarge is manual, via explicit buttons.
  Rationale given for why both exist: auto suits bulk layout work (lots
  of large objects, don't want to manage scale every grab); manual suits
  fine tweaking (you want an object to stay the scale you expect while
  being precise).
- **"It's about tools and objects you hold."** Every distinct operation
  is a distinct physical object you pick up -- a move tool, a separate
  rotate tool, a separate scale interaction -- not one tool with a mode
  switch. This directly shapes VR object manipulation: grab-and-move,
  rotate, and scale should each be their own held thing, not a shared
  gizmo-mode toggle.
- **"Cool is part of the requirement."** This is a game design tool;
  fun and cool factor are treated as an actual requirement of the
  system, not a nice-to-have layered on afterward.

## 3. Interaction Taxonomy (Functional, Not Aesthetic)

Three functional categories, deliberately separated from what they look
like:

1. **Keys** -- open/access things.
2. **Tools that change things** -- modify existing values/state (e.g. a
   tweak tool that dials a numeric value, with step-size buttons for
   coarse/fine adjustment).
3. **Tools that add or remove things** -- create or delete (a connector
   tool wires an output to an input; a cutter tool severs a connection;
   by extension, placing or deleting objects in the world).

What any of these look like -- a key shaped like a literal key, a tool
shaped like a dial or a pair of tongs -- is aesthetic, decided
per-theme (see §4), not architecture. Early discussion explored a
specific example (a "blue key" for a house, "salad tongs" for grabbing,
"a rotator" for turning, a "black key" touched to a machine to pop open
an in-place control panel) -- useful for grounding the taxonomy, but
none of those specific props, colors, or forms are meant to be taken as
decided. The one open question that example did surface and is still
genuinely unresolved: whether "portal into a separate design room" vs.
"the object opens up in place to reveal a panel" are two deliberate
tiers depending on the kind of object (a building gets a room, a small
machine gets an in-place panel), or just two possibilities that haven't
been chosen between yet.

## 4. Theming & Asset-Driven Tool Visuals

The visual representation of keys/tools/cart/etc. is a themeable,
swappable skin, not baked into engine code. A medieval-themed world
could render a "key" as a magic wand and "tools" as a shovel and picks;
something else could render them completely differently -- same
underlying functional system, different dressing. The dressing itself
should live as ordinary assets, loaded as a pack, with the specific
pack the VR editor experience uses being a **user preference** you
choose, the same way the base engine content pack is loaded today.

This is not new infrastructure to invent: `EngineAssetPack`
(`ensureInstalled`/`packId`/`version`) and `AssetCatalog::LoadAssetPack`
already load a versioned content pack at startup for the engine's base
content. The pattern already exists; applying it to a "VR editor tool
skin pack" is reuse, not new engineering.

## 5. Navigation: The Cart

The editor-mode vehicle ("the cart") is the primary means of covering
distance in the scene at world scale, used to travel to a point of
interest rather than teleporting or flying freeform as a disembodied
camera. Once near a point of interest, you exit the cart and explore
on foot at human scale -- ordinary scene inspection using the same
locomotion as being "in" the running game, not a special mode.

**Why the cart matters more than it might first seem**: being high
above something with nothing beneath you causes real vertigo in VR,
even though the identical situation on a flat screen (e.g. flying in
Minecraft) is fine, because your body is actually, physically "there."
An enclosure gives you a reference frame that solves this. The cart is
functionally required for comfortable height/flight in VR, not just
a themed vehicle.

The cart supports sitting -- and specifically, you are actually sitting
in a real chair while your avatar sits in the cart, so physical posture
matches virtual posture (a known VR comfort technique, reinforcing the
existing Sitting/Standing posture-detection behavior already described
in the local `docs/VR_SPATIAL_EDITOR.md` contract). In front of you in
the cart, a table holds the keys and tools -- read as the seated
equivalent of wearing a belt while standing, though this hasn't been
confirmed as a fixed rule.

Per §2, the cart is also where "cool is part of the requirement"
applies most directly -- it should be a vehicle worth being in, not
just a mechanically-necessary box.

## 6. Logic-Layer Access: Keys, Portals, Design Rooms

Scene logic and object-level logic are not shown as a 2D overlay --
they are separate physical places you travel to via a portal mechanic.

**Keys** live in a tray (on a belt while standing, or on the cart's
table while seated -- see §5), show/hide toggleable. Each key is scoped
to a different logic context -- an object key opens a portal into that
specific object's logic graph; a scene key opens a portal into the
scene-level logic graph. Using a key: grab it → a portal opens → walk
through → the key is checked out and returns to the tray automatically.
Whether additional key types exist for other scopes (per-system,
per-character, global) is an open question (see §11).

**Design rooms**, worked out in detail via a concrete walkthrough: you
hold a key and target a house. A portal takes you into a design room --
a smaller physical space containing a scaled-down model of the house
itself, plus its materials and functional components laid out as
organized, walkable things in that room, not one flat abstract graph.
Within the room you can open a specific component's node graph (e.g.
the front door's), grab a tweak tool and dial its open/close speed, or
edit the underlying nodes directly (e.g. flip locked/unlocked). Walking
back out returns you to the house in the world, at the point you left
it.

**This is recursive.** The same mechanic applies to a lamp inside the
house, not just the house itself as a top-level object -- click the
lamp, get its own design room (lamp on a table, its own layout around
it), tweak its brightness. Any object with its own logic can plausibly
be "entered" this way, at whatever scale makes it a usable room-sized
workspace, not only top-level scene objects.

**Open, explicitly not resolved**: whether some properties (a lamp's
brightness, say) could be "exposed" so a tweak tool works on them
directly in the world without portal-diving at all, while deeper edits
still require entering the design room -- two depths of editing. Not
committed to how, or whether, that split works.

**Portal behavior** (from the original spec, still standing): each
key's portal is scoped to that key's specific context, not a generic
graph browser. Walking through transitions you from "scene" space to
"graph" space -- the node graph becomes a physical, walkable
environment. Exiting returns you to the scene at the point you left.

## 7. Tool Belt (from the original spec)

All tools are grabbed (grip gesture) and used via point-and-poke or
direct manipulation -- standard Quest-style hand-tracking (finger-point
models a pointing hand, used to press/poke targets).

- **Connector tool** -- wires an output to an input. Grab the tool, grab
  a node's output connector, carry it (cable visually drapes/droops
  toward the floor while carried), walk it to the target input, plug it
  in. An input accepts one connection (occluded/locked once wired); an
  output can fan out to multiple inputs and stays available afterward --
  the same fan-out semantics already used in the shared asset dependency
  graph.
- **Cutter tool** -- severs an existing connection. Open question:
  whether the cut must be near a connection's endpoint, or can target
  anywhere along its length.
- **Tweak tool** -- adjusts a numeric value by physically turning it
  like a dial. Two thumb buttons control step size (one coarser, one
  finer) since turning alone is too slow for large ranges. Open
  question: behavior for multi-component values (vec3, color).
- **Text tool** -- a small keyboard object, belt-sized, that grows to
  full usable size on touching a text field and links to it (Scale-to-
  Hand in action). Typing is two-finger hunt-and-peck via point
  gestures, including a real backspace.

**Connection rendering**: cables are color-coded and physical-looking --
they drape/droop downward under simulated gravity rather than rendering
as clean vector lines, reinforcing the tactile, physical feel of the
whole system rather than reading as an abstract flowchart.

## 8. The Living World & Minigames/Experiences as Packaged Content

The world is persistent and always running -- you build inside the
world you'll play in, using the same interaction verbs as ordinary play
(the privileged character IS ordinary play, just with more allowed).
A self-contained mini-experience or minigame built this way is a
natural candidate for its own first-class, packageable asset kind --
its own Content Browser section, right-click to create, drop into
another world the same way a Pod already works today (this pattern
was just built for Pods this session: per-kind sections, right-click →
New, no separate browse UI). Not committed to as a specific build item
yet, but the natural extension once Pods-as-a-pattern exist.

One clarification made explicitly during discussion: none of this is
meant to import block-logic-style constraints (arbitrary signal
decay/propagation delay/spatial wiring limits). The physical cable
rendering in §7 is an *interaction metaphor* for readability in VR, not
a simulation constraint -- a wire is a real edge in a compiled graph,
evaluated instantly, not a signal that has to physically propagate and
can be blocked by geometry. Sensing/triggers can be arbitrary compiled
predicates (raycasts, entity/world queries, timers, eventually network
events), not limited to a fixed set of physical mechanisms. The
governing idea is "arbitrary compiled logic, given a spatial/tactile
front end because that's a good way for a human (and eventually an AI)
to author and reason about it" -- not "recreate what a block-logic game
can do, with nicer parts."

## 9. Long-Range Vision: Live World Editing & an AI Virtual Engineer

**The eventual goal**: a game can be set up, its server started, and
running live with real users connected -- and the owner/privileged
operator can modify the game *while it's running*, with or without AI
help ("feature X is wonky, fix it," "users want Y, make it happen"),
without stopping the server. This is explicitly why FRust is a real
LLVM-JIT-compiled-to-machine-code embedded language and not a toy
scripting layer -- hot-patching behavior at runtime needs to be a
first-class, high-performance operation, not a slow reload hack.

**What already exists toward this, confirmed against code**:
`apps/CreationEngine/Server/Source/Main.cpp` is a real headless
dedicated-server binary that loads an authored project/game/scene and
runs a fixed-tick loop calling the exact same `Simulation::Step` the
editor calls when playing -- its own comment states it's "the concrete
implementation of 'the same rule module runs identically client-side or
server-side.'" `EngineFrustHost::loadObjectBehavior` already recompiles
and hot-loads a `.frust` file into the running host at the mechanical
level.

**What's genuinely missing, not to be assumed away**: the server binary
does not open any network socket at all today -- `--port` is parsed and
printed but nothing binds or accepts a connection. There is zero
networking/replication code anywhere in the engine. And hot-swapping a
Pod's behavior while entities are already running an old version raises
real, unresolved questions -- does existing state carry over, is there
any versioning or rollback if a new version is broken, what happens to
a connected player mid-interaction. None of this is solved yet; it's
named here so it isn't silently assumed solved later.

**This round's actual target, explicitly**: lay the foundation
described in §1-§8 -- one live world, one privileged-avatar concept,
2D and VR as parallel front-ends, in-place play-testing. Live-push-to-
remote-clients infrastructure is the long-range goal and is
**explicitly out of scope** for the near-term build.

**AI Virtual Engineer**: near-term, a text chat panel with the AI,
using the same in-world panel system as the rest of the VR tool set.
Long-term, an embodied AI character that can walk around inside the
world alongside the designer and actually operate the engine -- open
panels, manipulate the scene, write/adjust FRust -- through the same
capability surface a privileged human character uses, not a bolted-on
special case. This is why the character/privilege model in §1 is worth
designing as "who's driving this character is an abstract input source"
(local desktop human, local VR human, and later: remote networked
human, AI agent) now, even though the embodied agent itself is future
work -- so plugging in an AI-driven character later doesn't require
re-architecting who can occupy that seat.

## 10. Confirmed Hardware Target

Meta Quest 2 (Touch controllers). This already matches existing code --
`OpenXRProvider.cpp` only binds the `/interaction_profiles/oculus/
touch_controller` interaction profile today, which is exactly right for
Touch controllers, not a gap to fix. Standard Quest 2 button layout
(A/B on the right controller, grip, trigger, thumbstick) maps directly
onto the auto-shrink/re-enlarge and other button-driven behaviors
described above.

## 11. Open Questions

Carried over from the original spec, still unresolved:

- Additional key/portal scopes beyond object-level and scene-level
  (per-subsystem, per-character, global)?
- Key re-entry behavior -- what happens if a user tries to re-grab a
  key that's already checked out (its portal open elsewhere)?
- Cutter targeting -- must a cut be near a connection's endpoint, or
  can it target anywhere along the cable?
- Tweak tool for multi-component values (vec3/color) -- one axis/
  channel at a time, or a separate tool for compound values?
- No dedicated tool yet identified for boolean toggles or color
  editing -- likely candidates (a toggle switch object, a color-wheel
  object) but unconfirmed.
- Tool-belt concurrency -- can multiple tools be held at once, or does
  grabbing a new one always replace what's in-hand?
- Portal exit/key return -- confirmed a key returns to the tray on use;
  unconfirmed whether exiting the portal is what triggers the return.

New from this session's discussion, also unresolved:

- Is "portal into a design room" vs. "object opens in place to reveal a
  panel" a deliberate two-tier system by object kind, or undecided?
- Does the table-in-the-cart replace the belt when seated, or
  supplement it?
- Does "expose a property for direct in-world tweaking" (skipping the
  design room entirely) exist as a real mechanism, and if so, how is a
  property marked as exposed?

## 12. Relationship to Existing Code (verified this session, not assumed)

Honest inventory of what's real today vs. what this vision requires,
so future work starts from the actual state rather than the spec's
aspirational one:

- **VR wand/gizmo/cart rendering already works** (`ViewportComponent`,
  `Source/Render/ViewportComponent.cpp`) -- ray-based entity selection
  (AABB hit-test only, no rotation/mesh accuracy yet), translate-only
  gizmo manipulation (rotate/scale exist on `EditorInteraction` but are
  never called from the VR path), a decorative (non-functional) cart
  mesh, and thumbstick free-fly locomotion.
- **No in-world 2D/text rendering exists at all** -- no billboard/quad
  renderer, no font atlas, no JUCE-`Image`-to-GL-texture path. Fully
  greenfield, though `Texture2D::CreateFromPixels` already exists as a
  ready upload sink and the shader-composer architecture makes adding a
  textured-quad program straightforward.
- **No player/character-controller concept exists anywhere.**
  `CharacterDefinition` is pure authoring metadata, never attached to
  an entity. `FoundationGameplay::Step` is a real, working gravity/
  move/jump/ground/respawn system (`CharacterMotor`/`RigidBody`) that
  nothing ever attaches to an entity or feeds real input -- dead code
  at runtime today despite being functionally complete for a basic
  character.
- **Play mode today only drives FRust script lifecycle**
  (`EngineFrustHost::beginPlay`/`tick`/`endPlay`), not gameplay physics
  or a player -- `MainComponent::SetPlaying` and `GameClientWindow` both
  currently just fly a camera around with no gravity or collision.
- **The dedicated server (`apps/CreationEngine/Server`) and FRust hot-
  reload (`EngineFrustHost::loadObjectBehavior`) both already exist
  mechanically**, aimed at exactly the long-range live-editing vision,
  but neither has networking or live-state-carryover semantics solved.
