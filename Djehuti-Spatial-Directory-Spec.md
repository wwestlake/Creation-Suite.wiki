# Djehuti Spatial Directory

## 1. Purpose

The **Spatial Directory** is the engine-wide runtime index that maps a geometric
question to a compact set of scene object handles.

It answers questions such as:

- What objects are within 5 metres of this character?
- Which interactable objects overlap this trigger volume?
- Which editor-selectable objects could this controller ray touch?
- Which renderable objects are candidate members of this camera frustum?
- Which streamable scene objects are near a player, drone, or camera?

It is **not** a relational database, scene graph, asset registry, renderer, or
physics engine. It is an in-memory broad-phase candidate index. Query callers
perform an exact test only after the Directory narrows the candidate set.

The canonical coordinate system is Djehuti world space: right-handed,
metres, with one world unit equal to one metre.

## 2. Design Goals

1. Make common geometric queries scale with local density, not every loaded
   entity in the scene.
2. Index both physical and non-physical objects: meshes, lights, triggers,
   editor helpers, cameras, Pods, sound emitters, and streamable scene roots.
3. Keep Jolt authoritative for collision resolution and physics-accurate
   raycasts. The Directory must never recreate Jolt bodies or duplicate its
   contact/broadphase state.
4. Support frequent movement without tree rebuild churn. Dynamic objects are
   a first-class workload: characters, VR hands, drones, projectiles, moving
   platforms, and physics results.
5. Give every result a stable engine entity/object identity, never a raw mesh
   pointer or renderer-owned reference.
6. Be deterministic for the same world state and query inputs. Returned
   handles are sorted by stable entity value before being exposed to FRust,
   Schematic nodes, editor tools, or game code.
7. Be debuggable: the editor can draw cells, AABBs, memberships, query shapes,
   candidate counts, and overflow entries.
8. Be a runtime cache. Scene files persist object metadata and bounds hints,
   but the live Directory is rebuilt as entities load.

## 3. Non-Goals

- No SQL, disk pages, joins, arbitrary text search, or asset search.
- No ownership of transform hierarchy; the existing scene/object model owns
  parent-child transforms.
- No narrow-phase mesh intersection, triangle raycasts, collision response,
  navmesh pathfinding, or occlusion queries.
- No forced use by every system. Static UI, unbounded sky objects, and global
  services do not need a spatial entry.
- No world-streaming implementation in the first release. The API must permit
  it later without changing callers.

## 4. Core Model

### 4.1 Bounds

Every indexed object has a **world-space axis-aligned bounding box** (AABB):

```cpp
struct SpatialAabb {
    Vec3 min;
    Vec3 max;
};
```

Bounds are inclusive. A zero-size point object is valid: `min == max`.
Negative coordinates are valid. Invalid values (`NaN`, infinity, min greater
than max) are rejected at the API boundary and must produce a diagnostic in a
development build.

The Directory indexes conservative bounds. A false positive is acceptable; a
false negative is not. A rotated mesh therefore uses the AABB of its complete
world-space oriented bounds.

### 4.2 Stable Handles

The public identity is an entity/object ID plus a generation value:

```cpp
struct SpatialHandle {
    entt::entity entity{entt::null};
    std::uint32_t generation = 0;
};
```

The generation prevents a stale queued update or query result from referring
to an entity slot reused after destruction. Internally, the Directory may use
a dense `uint32_t` record slot for speed, but that slot never leaves the
module.

### 4.3 Categories and Masks

An indexed object declares a category mask. Categories describe what a caller
may ask for; they do not replace Jolt collision layers.

```cpp
enum class SpatialCategory : std::uint32_t {
    Renderable       = 1u << 0,
    Interactable     = 1u << 1,
    Trigger          = 1u << 2,
    Physics          = 1u << 3,
    Character        = 1u << 4,
    AiTarget         = 1u << 5,
    AudioEmitter     = 1u << 6,
    Light            = 1u << 7,
    Camera           = 1u << 8,
    EditorSelectable = 1u << 9,
    Streamable       = 1u << 10,
    EditorOnly       = 1u << 11,
};
```

Objects may have multiple categories. Every query supplies `requiredMask` and
`excludedMask`; a record is eligible when it contains all required bits and
none of the excluded bits.

### 4.4 Mobility

```cpp
enum class SpatialMobility : std::uint8_t {
    Static,
    Dynamic,
    Transient,
};
```

- `Static`: normally unchanged after load, but may still be updated by editor
  authoring or a scene reload.
- `Dynamic`: moved by animation, Pods, character control, or physics.
- `Transient`: short-lived projectiles, effects, drag previews, and editor
  ghosts. It uses the same index but is tracked for profiling and expiry.

Mobility does not select a different public API in the first release. It is
stored so later optimizations can maintain separate static and dynamic index
snapshots without a caller-facing change.

## 5. Data Structures

The first implementation is a **sparse 3D hashed uniform grid**, not an
octree. It is the right first index for frequent movement and is easy to
visualize, test, and replace internally later.

### 5.1 Grid Configuration

```cpp
struct SpatialDirectoryConfig {
    float cellSizeMetres = 8.0f;
    std::uint32_t maxCellsPerObject = 64;
    std::uint32_t maxResultsPerQuery = 4096;
};
```

Eight metres is the initial default. It covers characters, props, and the
parkour course naturally while keeping neighbourhood queries compact. The
value is configuration, not a hard-coded gameplay rule.

Cell coordinates are signed integers:

```cpp
struct SpatialCellCoord {
    std::int32_t x;
    std::int32_t y;
    std::int32_t z;
};
```

Coordinate conversion uses `floor(worldCoordinate / cellSizeMetres)`, never a
C++ integer cast. This handles negative world positions correctly.

### 5.2 Record Table

```cpp
struct SpatialRecord {
    SpatialHandle handle;
    SpatialAabb bounds;
    std::uint32_t categories = 0;
    SpatialMobility mobility = SpatialMobility::Static;
    bool overflow = false;
    std::vector<SpatialCellKey> memberCells;
};
```

Records live in a dense vector indexed by an internal slot. A separate map
from entity to record slot provides O(1) lookup for update and removal.

### 5.3 Cell Table

```cpp
using SpatialCellKey = std::uint64_t;
using SpatialRecordSlot = std::uint32_t;
using CellBucket = SmallVector<SpatialRecordSlot, 8>;

std::unordered_map<SpatialCellKey, CellBucket> cells;
```

`SpatialCellKey` is a stable collision-free packing of three signed cell
coordinates into 64 bits, with range checks. Do not use an ad-hoc XOR hash that
can alias different cell coordinates into one logical key.

Each cell bucket contains only record slots. A record is inserted into every
cell touched by its AABB, unless it is classified as overflow.

### 5.4 Large-Object Overflow Table

An object that crosses more than `maxCellsPerObject` cells is not duplicated
through the grid. It is marked `overflow` and put in:

```cpp
std::vector<SpatialRecordSlot> overflowRecords;
```

Every bounded query tests the overflow list after normal cell candidates. This
keeps large terrain pieces, sky domes, huge building shells, and long bridges
from bloating normal cells.

The first implementation may use a vector because overflow objects should be
rare. If profiling proves otherwise, replace it with a loose octree or a
coarser sparse grid internally without changing the query API.

### 5.5 Duplicate Suppression

An object occupying multiple queried cells must occur once in the result.
Every query owns a monotonically increasing query stamp. Each record stores
its last-seen stamp. If stamps wrap, clear record stamps and restart at one.

Do not allocate an `unordered_set` for every query in the hot path.

## 6. Public API

The API belongs in a framework-agnostic EngineCore module, for example
`EngineCore/include/engine/spatial_directory.h` and
`EngineCore/src/spatial_directory.cpp`.

```cpp
class SpatialDirectory {
public:
    explicit SpatialDirectory(SpatialDirectoryConfig config = {});

    bool Insert(SpatialHandle handle, const SpatialAabb& bounds,
                std::uint32_t categories, SpatialMobility mobility);
    bool Update(SpatialHandle handle, const SpatialAabb& bounds,
                std::uint32_t categories, SpatialMobility mobility);
    bool Remove(SpatialHandle handle);
    void Clear();

    SpatialQueryResult QueryAabb(const SpatialAabb& bounds,
                                 const SpatialQueryFilter& filter) const;
    SpatialQueryResult QuerySphere(Vec3 centre, float radius,
                                   const SpatialQueryFilter& filter) const;
    SpatialQueryResult QueryRayCandidates(const SpatialRay& ray,
                                          const SpatialQueryFilter& filter) const;
    SpatialQueryResult QueryFrustumCandidates(const SpatialFrustum& frustum,
                                              const SpatialQueryFilter& filter) const;

    SpatialDirectoryStats GetStats() const;
    void CollectDebugGeometry(SpatialDebugSink& sink,
                              const SpatialDebugOptions& options) const;
};
```

`QueryRayCandidates` returns AABB ray-intersection candidates ordered by
entry distance. It does **not** claim a physics or triangle hit. A caller that
needs collision truth asks Jolt after candidate selection, or uses
`PhysicsWorld::CastRay` directly when only colliders matter.

`SpatialQueryResult` contains:

```cpp
struct SpatialQueryResult {
    std::vector<SpatialHandle> handles;
    bool truncated = false;
    std::uint32_t testedCandidates = 0;
};
```

Results are stable-sorted by entity ID except ray results, which sort by
distance then entity ID. A truncation flag prevents gameplay from silently
treating a partial result as complete.

## 7. Exact Query Rules

1. Convert the query bounds to an inclusive cell range.
2. Iterate existing buckets in that range; absent cells cost only one map
   lookup each.
3. Reject duplicate records using the query stamp.
4. Reject category-mask mismatches.
5. Run the exact query-shape versus record-AABB test.
6. Test overflow records by the same filter and exact test.
7. Stop at `maxResultsPerQuery`, set `truncated`, and return deterministic
   results.

Sphere queries use sphere-vs-AABB. Frustum queries test a record AABB against
the camera frustum. Rays use ray-vs-AABB and preserve the nearest entry
distance for sorting.

The Directory deliberately returns broad-phase candidates. Systems with their
own exact representation do the final step:

- Jolt for collider raycasts, sweeps, overlaps, and collision truth.
- Renderer for mesh-level culling and occlusion.
- Editor selection for mesh/pivot/vertex tests after object candidate lookup.
- Audio for attenuation and line-of-sight policy.

## 8. ECS and Scene Integration

### 8.1 Components

Add a lightweight component that declares indexable intent:

```cpp
struct SpatialComponent {
    SpatialAabb localBounds;
    std::uint32_t categories;
    SpatialMobility mobility;
    bool enabled = true;
};
```

`localBounds` is authored/imported mesh or logical bounds. The synchronizer
converts it to a world AABB from the entity transform. A trigger with no mesh,
a light, and an editor helper can all provide their own local bounds.

Do not store cell memberships in an ECS component. Those are volatile index
internals and belong inside `SpatialDirectory`.

### 8.2 Dirty Tracking

Any code changing an indexed entity's transform, bounds, categories, mobility,
or enabled state calls `SpatialSystem::MarkDirty(entity)`. It only marks the
entity; it does not mutate the Directory immediately.

Sources of dirtiness include:

- Blender/glTF scene creation and object destruction.
- Editor transform gizmo edits.
- Parent-transform propagation.
- Pod/FRust transform writes.
- Animation pose/object root motion.
- Physics interpolation writes.
- Collider/trigger/light bounds changes.

### 8.3 One Synchronization Point per Frame

The spatial index is synchronized after the final transform source for that
frame. Initial placement:

1. Pre-physics Pods may write intent/kinematic transforms.
2. Jolt runs its fixed steps.
3. Physics interpolation writes render-time transforms.
4. Transform hierarchy propagation completes.
5. **SpatialSystem flushes dirty entities to SpatialDirectory.**
6. Post-physics Pods, render culling, editor picking, and normal gameplay
   queries observe that coherent spatial snapshot.

This prevents the old sawtooth class of issue from creating half-updated
geometry depending on who happened to query first. If a pre-physics Pod needs
an immediate query after moving itself, it uses an explicit `FlushEntity`
escape hatch, documented as more expensive and restricted to the simulation
thread.

### 8.4 Destruction and Streaming

Entity destruction removes its spatial record before the ECS entity becomes
invalid. Scene unload removes all records belonging to the unloaded scene
roots. Loading inserts records after transforms and world bounds are final.

No query may return an entity that has been removed in the same synchronized
world state. Generation validation is performed before results cross a public
thread or FRust boundary.

## 9. Threading and Snapshots

The current world registry has a single authoritative synchronization model.
The first Spatial Directory implementation follows that model:

- Simulation/editor mutation and Directory flush run on the authoritative
  world thread under the existing world-registry lock.
- Queries on that thread are direct and allocation-conscious.
- The render thread receives an immutable per-frame spatial snapshot, built
  after the flush alongside the existing render snapshot/triple-buffer flow.
- The render thread never reads a mutable `unordered_map` while the simulation
  thread changes it.

Do not add ad-hoc locks inside every query. Snapshot publication gives render
and simulation a clear ownership boundary and avoids hidden lock contention.

The first snapshot may copy only compact records and packed cell buckets. It
does not copy ECS components, meshes, or physics objects.

## 10. Jolt Boundary

Jolt and Spatial Directory have different authority:

| Need | Authority |
| --- | --- |
| Find nearby interactables, lights, cameras, editor objects, and Pods | Spatial Directory |
| Filter candidate objects by geometric region or category | Spatial Directory |
| Rigid-body collision, contact events, sweep, physical raycast | Jolt `PhysicsWorld` |
| Physics layer collision rules | Jolt collision/object layers |
| Transform written by settled physics result | PhysicsWorld, then SpatialSystem indexes it |

A physics entity commonly has both `ColliderComponent` and `SpatialComponent`.
Their layer masks are intentionally independent: `Physics` can be a spatial
category, while Jolt's collision layer controls what physically collides.

## 11. FRust and Schematic Exposure

FRust nodes must expose semantic queries, not raw cell keys or mutable index
records. First nodes:

- `core.spatial.nearbySphere`: centre, radius, required/excluded categories,
  returns object-reference collection.
- `core.spatial.overlapBox`: box transform/extents plus category filter,
  returns object-reference collection.
- `core.spatial.rayCandidates`: origin, direction, distance, categories,
  returns ordered object references and distances.
- `core.spatial.closest`: same filter plus radius, returns optional object
  reference and distance.

Nodes are read-only. No Schematic or FRust code receives direct access to
cell buckets, record slots, or update APIs.

Physics-specific Schematic nodes remain under `core.physics` and call Jolt.
An editor-facing node may combine Directory candidate filtering with an exact
selection test, but its result must state which stage produced the hit.

## 12. Debugging and Telemetry

The editor needs a Spatial Directory overlay with toggles for:

- Grid cell wireframes around the active camera, player, or selected object.
- Record AABBs coloured by mobility/category.
- Overflow AABBs in a distinct warning colour.
- Last query shape, tested cell count, candidate count, result count, and
  whether it truncated.
- Per-cell occupancy heatmap.
- List of a selected entity's current bounds, memberships, and categories.

Profile counters per frame:

- live records; static/dynamic/transient record counts;
- occupied cells and average/max cell occupancy;
- overflow record count;
- inserts, updates, removals, and dirty flush count;
- query count, cells examined, candidates tested, returned results, and
  truncations by query type.

Development assertions:

- every member-cell bucket references a live record;
- every non-overflow record is present in precisely the cells listed by its
  membership list;
- no record appears twice in one bucket;
- every indexed entity is alive and has an enabled `SpatialComponent`;
- world bounds are finite and valid.

## 13. Tests

### 13.1 Unit Tests

1. Insert an object at positive and negative coordinates; verify correct
   floor-based cell membership.
2. Query a point-sized, single-cell, and multi-cell AABB; each returns the
   object exactly once.
3. Update a moving object across cells; old-cell queries stop returning it and
   new-cell queries return it.
4. Remove an object; it never appears again and leaves no empty-membership
   corruption.
5. Filter every required/excluded category combination.
6. Test AABB, sphere, frustum, and ray candidate exact checks against known
   fixtures.
7. Insert an object spanning more than `maxCellsPerObject`; verify it uses the
   overflow table and is still discoverable.
8. Force a result cap; verify `truncated` is true and result ordering remains
   deterministic.
9. Destroy and recreate an entity slot; stale handles fail generation
   validation.
10. Verify invalid bounds reject safely without changing the index.

### 13.2 Engine Integration Tests

1. Load the parkour arena, index all roots/child objects, and query its start,
   climb, drop, and finish regions by category.
2. Move a Pod-driven object during pre-physics, flush after transform sync,
   and verify post-physics query sees its current location only.
3. Drop a Jolt physics ball, interpolate transforms, then verify a nearby
   query follows its visual/gameplay transform every frame.
4. Ray-select an editor object with no collider; Directory returns it while
   Jolt does not claim a collision hit.
5. Raycast a physical object; compare Directory candidate inclusion with Jolt
   physics hit, without requiring them to be the same abstraction.
6. Publish a render snapshot while simulation updates the next frame; verify
   no mutable-index access occurs from the render thread.

### 13.3 Performance Gates

Initial benchmark scenes should include:

- 10,000 static props across a 1 km by 1 km area.
- 1,000 moving objects crossing cells.
- 100 transient projectiles.
- 100 radius queries and 20 ray queries per frame.

The benchmark records timing and candidate counts. Set hard performance budget
numbers only after measuring this machine and the first real game scene; do
not invent a target before baseline data exists.

## 14. Future Extensions

These are deliberate extension points, not first-release requirements:

- Multi-resolution grids: 8 m gameplay cells plus 64 m and 512 m streaming
  cells, all behind the same query API.
- Static/dynamic split: immutable static snapshot plus a small dynamic grid.
- Coarse octree or BVH for a large overflow population.
- World partition/streaming metadata keyed by grid cells.
- GPU-friendly render-culling structure compiled from the immutable snapshot.
- Per-category compact indexes if profiling shows category filters dominate.
- Interest management for multiplayer/network replication.

## 15. Implementation Order

1. Implement math types and exact AABB/sphere/ray helpers with unit tests.
2. Implement records, sparse cell table, memberships, duplicate stamps, and
   insert/update/remove tests.
3. Add query filters and deterministic result ordering.
4. Add `SpatialComponent` and the one post-transform synchronization system.
5. Add Jolt/physics-transform integration and destruction hooks.
6. Add editor debug overlay and profiling counters.
7. Add read-only FRust/Schematic query nodes.
8. Build render snapshots and only then profile whether renderer-specific
   culling needs a different internal index.

## 16. Reference Principles

Unreal Engine's renderer keeps a dedicated primitive octree with per-entry
index IDs and uses it to prune visibility work; it also maintains separate
indexes for different domains such as local lights. Djehuti should borrow the
separation-of-concerns principle, not Unreal's full renderer complexity.

Jolt owns a collision broadphase organized around physical object layers. Its
broadphase remains the physical truth; Djehuti's Spatial Directory is the
general object-query system above it.

References:

- Unreal Engine World Partition: https://dev.epicgames.com/documentation/unreal-engine/world-partition-in-unreal-engine
- Jolt BroadPhaseLayer: https://jrouwe.github.io/JoltPhysicsDocs/5.2.0/class_broad_phase_layer.html
- UE renderer source reviewed through the licensed EpicGames/UnrealEngine
  repository: `PrimitiveSceneInfo.h`, `ScenePrivate.h`, `RendererScene.cpp`,
  and `SceneVisibility.cpp`.
