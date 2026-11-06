# Medae file formats

This page describes all three formats in the Medae family.

**General rules for all files:**
- Encoding — UTF-8, line endings — `\n` (LF).
- Comments with `//` are supported.
- The first command is always `n <format_version> <name>` — the file format version and the file/object name.
- Floating-point numbers use `.` (for example, `0.5`).
- Many of them are similar to `.obj`.

> **⚠️ Important about rotations.** In Medae animation and model files (both `.mmod` and `.manim`), Euler angles are specified **in degrees** in XYZ order. However, internally, when loaded into the engine/viewer, they are converted to quaternions. This means the file stores a human-friendly representation, while interpolation between frames is performed correctly — via SLERP in quaternion space.

---

## 1. `.mmod` — MedaeModel

Describes a single model made of meshes with vertices, normals, UV coordinates, triangles, and supports an object hierarchy.
The `{` and `}` symbols are ignored in `o` for convenience.

### Commands

| Command | Arguments                     | Purpose                                      |
|---------|-------------------------------|----------------------------------------------|
| `n`     | `version name`                | Format version and model name                |
| `m`     | `materialName`                | Bind a material (`.mmat`) to the entire model |
| `o`     | `id pos size rotate parentid` | Define an object node in the hierarchy       |
| `i`     | `"name"`                      | Assign a name to the object                  |
| `v`     | `x y z`                       | Vertex position                              |
| `vn`    | `x y z`                       | Normal                                       |
| `vt`    | `u v`                         | Texture coordinate                           |
| `p`     | `v/vt/vn ...`                 | Polygon (indices separated by `/`, 1-based)  |

### Object fields `o`

- `id` — unique object identifier (string or number).
- `pos` — position `{x y z}`.
- `size` — scale `{x y z}`.
- `rotate` — rotation in **Euler angles** `{x y z}` (in degrees, XYZ order).
- `parentid` — parent `id`; `-1` (or `root`) for the root object.

When loading, the `rotate` field is converted to the quaternion `Q = Qx·Qy·Qz` for further calculations and interpolation.

Vertices and polygons are bound to the last specified object. Also, the material is bound to all objects until a new material is declared.

### Example

```mmod
n 1.0 my_model
m my_material
o 0 {0 0 0} {1 1 1} {0 0 0} -1
o 1 {2 0 0} {1 1 1} {0 45 0} 0
i "plane"
v 0 0 0
v 0 0 1
v 1 0 0
v 1 0 1
vn 0 1 0
vt 0 0
vt 0 1
vt 1 0
vt 1 1
p 1/1/1 2/2/1 4/4/1
p 3/3/1 1/1/1 4/4/1
// All vertices and polygons are bound to object 1. The object, in turn, is bound to the material my_material
```

Here:
- root object `0` has no parent;
- child object `1` is offset by `+2` along X and rotated by `45°` around Y;
- mesh `"plane"` — a model made of 2 polygons.

---

## 2. `.mmat` — MedaeMaterial

Describes a material (supports PBR).

### Commands

| Command             | Arguments                 | Purpose                        |
|---------------------|---------------------------|--------------------------------|
| `n`                 | `version name`            | Format version and material name |
| `albedo`            | `texturePath`             | Base color texture             |
| `normal`            | `texturePath`             | Normal map                     |
| `metallicRoughness` | `texturePath`             | Packed metal/rough             |
| `occlusion`         | `texturePath`             | AO map                         |
| `emissive`          | `texturePath`             | Emission                       |
| `baseColorFactor`   | `r g b a`                 | Multiplier for albedo          |
| `metallicFactor`    | `float`                   | Metallic `[0..1]`              |
| `roughnessFactor`   | `float`                   | Roughness `[0..1]`             |
| `emissiveFactor`    | `r g b`                   | Emission multiplier            |
| `normalScale`       | `float`                   | Normal map strength            |
| `occlusionStrength` | `float`                   | AO strength                    |
| `alphaMode`         | `opaque \| mask \| blend` | Transparency mode              |
| `alphaCutoff`       | `float`                   | Cutoff threshold (for `mask`)  |
| `doubleSided`       | `true \| false`           | Draw both sides                |

### Example

```mmat
n 1.0 my_material
albedo my_albedo_texture
// normal my_normal_texture
// metallicRoughness my_metallicRoughness_texture
// occlusion my_occlusion_texture
// emissive my_emissive_texture
baseColorFactor 1 1 1 1
// metallicFactor 1.0
// roughnessFactor 1.0
// emissiveFactor 0 0 0
// normalScale 0
// occlusionStrength 1.0
alphaCutoff 0.5
alphaMode mask
doubleSided false
```

Default values (if the parameter is not specified):
- `baseColorFactor = 1 1 1 1`
- `metallicFactor = 1.0`, `roughnessFactor = 1.0`
- `emissiveFactor = 0 0 0`
- `normalScale = 1.0`, `occlusionStrength = 1.0`
- `alphaMode = opaque`, `alphaCutoff = 0.5`
- `doubleSided = false`

---

## 3. `.manim` — MedaeAnimation

Keyframe animation of object transforms.

### Commands

| Command | Arguments | Purpose |
|---------|-----------|---------|
| `n` | `name` | Animation name |
| `e` | `"nodeId" "target"` | Bind to an object |
| `t` | `time` | Start a keyframe at time `time` (seconds, float) |
| `p` | `x y z` | Position in this frame |
| `r` | `x y z` | Rotation in **Euler angles** (degrees, XYZ) |
| `s` | `x y z` | Scale in this frame |

Default values (if the parameter is not specified):
- `p = 0 0 0`
- `r = 0 0 0`
- `s = 0 0 0`

### Example

```
n my_anim
e "root" "plane"
t 0.0
p 0 0 0
r 0 0 0
s 1 1 1
t 1.0
p 0 2 0
r 0 90 0
s 1 1 1
```

Here, object `root` rises by `+2` along Y and rotates by `90°` around Y over 1 second. Internally, the rotation is interpolated as a quaternion from `(0,0,0)` to `(0,90,0)`.

---

## 4. `.malist` — MedaeAssetList

A registry of assets: maps a logical **id** to a **relative path** and an **asset type**. Used by the server/client to resolve references (materials → textures, models → materials, etc.) without hardcoding paths in gameplay logic.

> **⚠️ Exception to the general rule:** the header is `n <format_version>` — there is **no name field**, unlike other types. Only version `1.0` is accepted.

### Commands

| Command  | Arguments        | Purpose                                            |
|----------|------------------|----------------------------------------------------|
| `n`      | `version`        | Format version (only `1.0` supported)               |
| `<type>` | `id "path"`      | Register an asset of the given type                 |

Supported asset types:

| Type string | AssetType    | Typical file        |
|-------------|--------------|---------------------|
| `model`     | `MODEL`      | `.mmod`             |
| `animation` | `ANIMATION`  | `.manim`            |
| `material`  | `MATERIAL`   | `.mmat`             |
| `texture`   | `TEXTURE`    | `.png`              |

### Validation rules

- `id` must match `[a-zA-Z0-9_-]{1,64}`.
- `path` must be a **valid relative path** (no absolute paths, no escaping the asset root).
- The path may be wrapped in `"..."` — the parser splits tokens **respecting quotes**, so paths containing spaces are allowed: `model plane "models/my plane.mmod"`.
- `id` must be **unique within the same type** (duplicates are rejected; the same id in different types is fine).

### Example

```malist
n 1.0

// Models
model plane          "models/plane.mmod"
model crate          "models/crate.mmod"

// Materials
material plane_mat   "materials/plane.mmat"
material crate_mat   "materials/crate.mmat"

// Textures
texture plane_albedo "textures/plane_albedo.png"
texture plane_nrm    "textures/plane_normal.png"

// Animations
animation plane_idle "anims/plane_idle.manim"

---

## Summary table of extensions

| Extension | Type |
|-----------|------|
| `.mmod`    | Model + hierarchy |
| `.mmat`    | Material |
| `.manim`   | Animation |
| `.malist`   | Assets list |