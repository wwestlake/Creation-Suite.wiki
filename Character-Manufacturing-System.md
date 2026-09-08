# Character Manufacturing System

The Character Manufacturing System is a suite capability for turning artist-authored body, clothing, rig, material, and animation assets into reusable, validated game characters. It is not a replacement for Blender or other DCC tools. Artists retain normal modeling, sculpting, UV, texture-painting, and animation workflows; the Suite makes the results composable, reproducible, and usable by Engine, Modeler, Movie, Live, and future tools.

## Shared Shape

The system separates four things that should not be fused together:

- **Source assets:** editable body meshes, high-detail sculpts, textures, garments, rigs, and animation clips.
- **Character recipe:** a versioned description of selected source assets, parameter values, clothing/equipment selections, behavior references, and build profile.
- **Character definition:** a generated, validated asset that game scenes can reference by stable VFS identity.
- **Character instance:** one placed scene actor with transform, saved state, inventory/progression, and a reference to its Character Definition.

The recipe is editable. The generated definition is a reproducible build product. A scene never depends on an artist's machine path or an open Blender file.

## Primary Use Case

A game designer creates reusable base character types -- human or non-human -- with body, rig, textures, animations, clothing catalog, and approved appearance controls. The designer can publish named NPC or starter-character variations by changing age appearance, height, weight, muscularity, hair, materials, garments, and equipment without copying the original art source.

The designer also configures the game's character-selection experience: allowed base types, exposed appearance controls and ranges, permitted clothing/hair/material choices, and the number of characters a player profile may create.

A player selects an allowed base type, makes only the permitted appearance and clothing changes, and begins play with a saved character instance. Games that allow multiple characters keep each instance's appearance, equipment, progression, and world state distinct while retaining the same base-type compatibility contract.

## Shared Math Foundation

The first implementation lives in the shared suite layer, not inside Djehuti Engine:

`shared/CharacterSystem/include/creation/characters/CharacterManufacturingMath.h`

It is a dependency-free header-only C++ library. It contains deterministic math for:

- measuring mesh bounds, height, width, depth, and ground offset
- deriving policy-controlled physics capsule dimensions
- evaluating sparse weighted body-shape targets
- normalizing body/material blend weights
- validating and normalizing skeletal vertex weights
- evaluating triangle/barycentric surface bindings for fitted garments

It has no UI, renderer, VFS, Blender, physics, or Engine dependency. Any Djehuti tool can use it. Tool-specific code converts its own mesh data to the shared value types at the boundary.

## FRust Role

FRust coordinates and validates manufacturing work; it does not replace a DCC application's mesh-editing tools. The eventual node surface includes recipe creation and parameter changes, shape evaluation, garment fitting, rig/animation validation, preview build, publish build, and typed reports for errors, warnings, and measurements.

The persisted recipe remains declarative data. Generated FRust code is an evaluator, not the only representation of the recipe.

## Clothing

Clothing is modular, not permanently welded into a particular body mesh.

- Skinned garments normally share the character's canonical skeleton.
- Rigid equipment attaches to named rig anchors.
- Surface-conformed garments record a compatible body triangle, barycentric position, and normal offset during build; they follow body shape without doing expensive nearest-surface searches during gameplay.
- Garments declare slots, compatible skeleton/body families, coverage regions, layer order, and material/LOD references.
- Coverage data hides body regions under clothing without destructively deleting faces from the master body.

The first quality target is modest and useful: shirt, trousers, footwear, and one rigid carried item surviving a neutral, walk, run, jump, crouch, arm-raise, and seated pose stress test.

## Character and Camera

One character system supports first person, follow camera, top down, detachable fly/drone, cinematic, and VR views. The character owns its body, animation, physics, inventory, capabilities, and anchors. A separate Camera Director owns view behavior and can attach to named anchors, orbit a character, detach within game policy, or hand off to cinematic recording.

Possession links a controller to a subject. The subject can be a person, robot, animal, vehicle, turret, or drone. A game may restrict which camera or possession capabilities a player can access without creating a different category of character.

## Blender and MakeHuman

MakeHuman is an optional upstream art tool. Its exported characters and bundled CC0 assets may enter the art pipeline, but Djehuti does not embed its AGPL application code. The normal flow is:

`MakeHuman or artist source -> Blender refinement -> Djehuti Bridge -> VFS asset -> validated Character Definition`

Blender validates scale, ground placement, canonical rig and anchor contract, weight limits, UVs, material maps, and real animation curves before export. High-detail sculpt work is baked into game-ready normal, AO, curvature, and optional displacement maps rather than forcing every detail into runtime geometry.

## First Proof

1. Import one MakeHuman-derived, Blender-validated body at canonical two-meter scale.
2. Publish a recipe with a small parameter set and canonical skeleton.
3. Add shirt, trousers, footwear, and one rigid prop.
4. Produce a Character Definition with Idle, Walk, Run, Jump, Fall, and Land animations.
5. Place and possess it in Djehuti Engine.
6. Switch first-person, follow, top-down, and detachable fly camera modes without changing the character asset.
7. Save, reopen, and rebuild entirely from VFS references.

## Delivery Order

1. Define and test VFS-backed base type, recipe, definition, policy, instance, and roster schemas.
2. Validate Dave's Blender export at canonical scale and publish him as the first base type.
3. Build a small morph library and deterministic recipe preview/publish path.
4. Add shirt, trousers, boots, and a rigid prop as modular garments.
5. Build the Engine designer panel and publish named variants plus a player customization policy.
6. Build player selection and multiple-character roster support.
7. Connect published characters to possession, Camera Director modes, and reusable FRust locomotion.

The detailed implementation plan lives at `apps/CreationEngine/docs/CHARACTER_CREATOR_IMPLEMENTATION_PLAN.md`.

## Related Documents

- `apps/CreationEngine/docs/CHARACTER_MANUFACTURING_SYSTEM_SPEC.md`
- `apps/CreationEngine/docs/CHARACTER_AND_CAMERA_SYSTEM_PLAN.md`
- [[Shared-First-Feature-Design]]
