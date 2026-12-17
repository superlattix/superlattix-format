# Superlattix model format – serialisation convention 2.1.9

Schema 2.1 · Convention 2.1.9

> **Status:** the schema and the convention are provisional and may change between versions. A file valid under one version may be read differently by a later one. Every change is recorded in the [changelog](../../CHANGELOG.md). See also the [Terms of Service, Section 7](https://superlattix.com/pages/terms.html), for how the editor treats files.

---

## 1. Purpose and scope

This document specifies how a Superlattix model is represented in XML – the format the Superlattix editor uses to save, open and export models.

The specification has two parts.

The **schema** (XSD) defines the container: the elements and attributes a model file may contain, their order and their primitive types.

The **serialisation convention** defines the meaning: for each element variety, which fields are significant, how their values are interpreted and what constraints apply to them. The schema deliberately constrains little – a single generic element type carries every variety – so most of what makes a file interpretable lives in the convention.

A file can be valid against the schema and still be misread if it does not follow the convention. This document treats a file as conformant only when it satisfies both.

This document specifies the **unspecialised serialisation convention** – the general-purpose convention used by the editor. Other conventions, optimised for specific workflows, may be specified separately against the same schema.

### Audience

This specification is written for anyone who reads or writes Superlattix model files outside the editor – for example, researchers scripting structures and developers building tools on the format. The example models in this repository follow this convention and can be read alongside it.

### Conventions used in this document

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119). Field names refer to the XML: `pos` is the `<pos>` child of an element, `size/@l` is the `l` attribute of its `<size>` child, `@specifier` is the element's `specifier` attribute.

---

## 2. Schema and convention

The schema fixes the shape of a file: one `<model>`, its `<metadata>`, then any number of `<element>`s followed by any number of `<body>`s, each carrying the same set of generic fields (`pos`, `start`, `end`, `dir`, `size`, and the attributes `variety`, `uid`, `specifier`). The schema does not know what a rect or a helix is; `variety` is a string, and every coordinate is an optional float.

The convention gives those generic fields their meaning for each variety (Sections 6 and 7) and adds the rules the schema cannot express: value ranges, required relationships between fields, and what readers and writers must do (Sections 5 and 8).

Every field of every variety is one of three kinds:

| Kind | Writers | Readers |
| --- | --- | --- |
| **Significant** | MUST write a value meeting the variety's constraints | MUST interpret it as specified |
| **Unused** | MUST write zero (empty for `uid`) | MUST ignore its value |
| **Reserved** | MUST write zero | MUST treat the element as unreadable (Section 5.5) if the value is non-zero |

Reserved fields are kept free for a meaning that a later convention may give them. Rejecting non-zero values now guarantees that no accepted file can be misread when that happens.

A model represents a single state. Each file is a snapshot: the format records no history and no identity across saves.

---

## 3. Versioning

The `<format>` element carries three version components:

| Component | Meaning |
| --- | --- |
| `version_major`, `version_minor` | The **schema version**. MUST match the XSD named in `schema/@href`: `2.1` means `v2.1.xsd`. |
| `version_patch` | The **convention's serial number** within that schema version. `2.1.9` reads as "convention 9 of schema 2.1". |

A higher convention number means a later convention, not a better or more compatible one. Versions carry chronology, not precedence.

When the schema version changes, the convention serial restarts. The first convention of each new schema version states in the changelog which convention of the previous schema it derives from, and what differs.

A schema version is released when its XSD is published at `https://superlattix.com/schema/`. A published XSD does not change: any later change produces a new schema version. No version is final, and none takes precedence over another.

### Rules for readers

A reader MUST reject a file whose convention it does not support. A reader MUST also reject a file whose `schema/@href` does not name the XSD for its `major.minor`.

Which conventions the Superlattix editor accepts, and how it treats files written under other conventions, is stated at [superlattix.com/schema](https://superlattix.com/schema/).

### Anticipated changes

Versioning is expected to move towards named conventions declared per variety, with directional conversions between them and no primacy of one convention over another. The version components are therefore typed as tokens, not numbers (Appendix A), so that letters or words can be used later. The reader rule above is phrased in terms of supported conventions so that it survives that change.

---

## 4. Document structure

```xml
<model>
  <metadata>
    <format id="superlattix" version_major="2" version_minor="1" version_patch="9"/>
    <schema href="https://superlattix.com/schema/v2.1.xsd"/>
    <created at="2026-10-04T12:00:00Z" tool="superlattix-editor" tool_version="0.6.24"/>
  </metadata>
  <element variety="…" uid="…" specifier="…">…</element>
  …
  <body variety="…" uid="…" specifier="…">…</body>
  …
</model>
```

**`<format>`** – `id` MUST be `superlattix`. The version components are described in Section 3. All four attributes are required.

**`<schema>`** – `href` names the XSD the file follows.

**`<created>`** – `at` is the time the file was written (UTC, RFC 3339, seconds precision). Because each file is a snapshot, this is the creation time of that snapshot, not of a model that persists across saves. `tool` and `tool_version` identify the writer.

**Elements and bodies.** All `<element>`s precede all `<body>`s. A model MAY contain no elements and no bodies; an empty model is valid. The order of elements carries no meaning, and neither does the order of bodies: writers MAY emit them in any order, and readers MUST NOT attach meaning to it. Rendering order is determined by depth, not by file order.

Within an element or body, the children appear in the order `pos`, `start`, `end`, `dir`, `size`; a body's `genesis` children precede them.

---

## 5. Common rules

### 5.1 Coordinates and units

Coordinates are in **model units** in a right-handed coordinate system with axes X, Y and Z. Model units are abstract: Superlattix models are schematic, not dimensionally accurate. All values are 32-bit floats (`xs:float`).

Every coordinate and size MUST be finite. `NaN` and infinities are not valid values in any field.

`-0` is equivalent to `0`. Writers SHOULD NOT write `-0`; readers MUST treat it as `0`.

### 5.2 Vectors, directions and tolerances

A field described as a **unit vector** need not be exactly unit length in the file: readers normalise it. It MUST be non-zero and finite.

A field described as an **axis direction** (for example, "`+X`, `+Y` or `+Z`") is accepted when it is within the direction tolerance of one of those directions after normalisation, and is then treated as exactly that direction.

| Constant | Value | Meaning |
| --- | --- | --- |
| `DIR_TOL` | 1 × 10⁻⁴ | Tolerance for unit directions, perpendicularity and axis alignment |
| `PLANE_TOLERANCE` | 0.001 | Tolerance, in model units, for a point lying in a plane |
| `MIN_EXTENT` | 0.1 | Smallest extent, length or radius of any element, in model units |

### 5.3 Guide planes

Most elements are drawn on a **guide plane**: an axis plane whose normal is `+X`, `+Y` or `+Z`. Guide planes are one-sided, so writers write a positive normal. Where a variety records its guide plane, it does so in `dir`.

For elements drawn from `start` to `end` on a guide plane (segment, arrow, Belgian and British arrows, wave line), the guide plane passes through `start`. `end` MUST lie in that plane within `PLANE_TOLERANCE`; writers SHOULD write `end` projected exactly into it.

### 5.4 Minimum size and degenerate elements

Every extent, length and radius MUST be at least `MIN_EXTENT`. An element below this size is **degenerate**. Writers MUST NOT write degenerate elements.

### 5.5 Elements that cannot be read or written

An element that violates the convention – degenerate, or invalid in any other way – is **unreadable**. An unreadable element never prevents the rest of a model from being read or written:

- A **reader** omits each unreadable element, and every body that depends on it, and loads the rest of the model.
- A **writer** omits any element that fails validation, and every body that depends on it, and writes the rest.

Only **file-level** problems cause a reader to reject a whole file: XML that cannot be parsed, a file that is not a Superlattix model (`format/@id`), an unsupported schema or convention version, or a `schema/@href` that does not match the version.

### 5.6 Identifiers

`@uid` identifies an element that a body can reference. In this convention, **every rect carries a `uid` and no other element does**: rects are the base elements of cuboids. Other varieties write an empty `uid`.

A `uid` is a decimal unsigned 64-bit integer, written without sign or leading `+`. It MUST be unique within a file, and MUST NOT be `18446744073709551615` (`u64::MAX`). `uid`s are opaque: they are neither dense nor ordered, gaps are expected, and readers MUST NOT infer anything from their values. If two elements share a `uid`, the reader loads the first and omits the others as unreadable (Section 5.5).

Bodies write an empty `uid`.

### 5.7 The specifier

`@specifier` is an unsigned byte (0–255) whose meaning depends on the variety. Varieties that do not use it write `0`.

### 5.8 The start direction of round shapes

Shapes with rotational symmetry about an axis – the helix and the circle – start at a fixed angle that depends only on their axis. The **canonical start direction** for an axis `n` is:

| Axis `n` | Canonical direction `u₀` |
| --- | --- |
| `+X` | `+Y` |
| `+Y` | `+Z` |
| `+Z` | `+X` |

rotated right-handedly about `n` by the angle `HELIX_PHASE` (currently 0). The start direction is not stored in the file; it is fixed by the convention, and changing `HELIX_PHASE` is a convention change.

---

## 6. Element catalogue

Varieties are grouped for navigation only. A shared group does not imply a shared convention: each variety's field usage is specified independently.

| Group | Varieties |
| --- | --- |
| Lines | `segment`, `arrow`, `belgian_arrow`, `british_arrow`, `wave_line` |
| Planar shapes | `rect`, `hexagon`, `circle` |
| Non-planar shapes | `helix`, `sphere` |
| Symbols | `particle`, `normal_arrow` |

Unless stated otherwise in a variety's table, every field not listed is **unused** (Section 2).

### 6.1 Lines

#### `segment`

A straight line between two points on a guide plane.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `start` | First endpoint | Finite |
| `end` | Second endpoint | In the guide plane through `start`; at least `MIN_EXTENT` from `start` |
| `dir` | Guide-plane normal | `+X`, `+Y` or `+Z` |

```xml
<element variety="segment" uid="" specifier="0">
  <pos x="0" y="0" z="0"/>
  <start x="597.65625" y="707.70264" z="0"/>
  <end x="697.0215" y="796.26465" z="0"/>
  <dir x="0" y="0" z="1"/>
  <size l="0" w="0" h="0"/>
</element>
```

#### `arrow`

A line from tail to tip with a triangular arrowhead: a golden triangle (36° apex) whose base is perpendicular to the shaft.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `start` | Tail | Finite |
| `end` | Tip | In the guide plane through `start`; at least `MIN_EXTENT` from `start` |
| `dir` | Guide-plane normal | `+X`, `+Y` or `+Z` |
| `size/@w` | Arrowhead base length | At least `MIN_EXTENT`; the editor writes 8 |

The arrowhead is symmetric about the shaft, so the guide plane's orientation does not affect its shape.

#### `belgian_arrow` and `british_arrow`

Block arrows from the midpoint of their base to the apex of their head. Their proportions are fixed; neither variety has size parameters.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `start` | Midpoint of the base | Finite |
| `end` | Apex of the head | In the guide plane through `start`; at least `MIN_EXTENT` from `start` |
| `dir` | Guide-plane normal | `+X`, `+Y` or `+Z` |

#### `wave_line`

A sine-like wave along a centreline on a guide plane.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `start`, `end` | Endpoints of the centreline | `end` in the guide plane through `start`; at least `MIN_EXTENT` apart |
| `dir` | Guide-plane normal | Unit vector; the editor writes `+X`, `+Y` or `+Z` |
| `size/@w` | Amplitude: the peak deviation from the centreline, i.e. half the wave's peak-to-peak height | Finite; zero draws a straight line |
| `@specifier` | Number of periods | 1–255 |

For a positive amplitude, the first half-period bulges towards `dir × (end − start)`; a negative amplitude mirrors the wave. Each half-period is drawn as a cubic Bézier curve whose control points are offset by 4/3 of the amplitude, so that the curve peaks at exactly the amplitude.

```xml
<element variety="wave_line" uid="" specifier="3">
  <pos x="0" y="0" z="0"/>
  <start x="197.20459" y="554.07715" z="0"/>
  <end x="403.19824" y="553.833" z="0"/>
  <dir x="0" y="0" z="1"/>
  <size l="0" w="50" h="0"/>
</element>
```

### 6.2 Planar shapes

#### `rect`

A rectangle with one axis-aligned edge.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `@uid` | Identifier, referenced by cuboids | Required (Section 5.6) |
| `pos` | Origin corner: the corner from which the rect extends by `l` along `start` and by `w` along `dir × start` | Finite |
| `start` | Edge direction `u` | `+X`, `+Y` or `+Z` |
| `dir` | Normal `n` | Unit vector, perpendicular to `start` |
| `size/@l` | Extent along `start` | At least `MIN_EXTENT` |
| `size/@w` | Extent along `dir × start` | At least `MIN_EXTENT` |

With `v = n × u`, the rect's vertices are `pos`, `pos + l·u`, `pos + l·u + w·v` and `pos + w·v`, in that order, counter-clockwise about `n`. The handedness `v = n × u` is part of the convention: a reader computing `u × n` would place the rect on the wrong side of its origin.

The normal need not be axis-aligned. A **tilted** rect has `start` along an axis and `dir` anywhere in the plane perpendicular to it; the editor currently creates tilted rects with `start = +Z`.

```xml
<element variety="rect" uid="647" specifier="0">
  <pos x="700" y="0" z="100"/>
  <start x="0" y="0" z="1"/>
  <end x="0" y="0" z="0"/>
  <dir x="0" y="1" z="0"/>
  <size l="200" w="200" h="0"/>
</element>
```

Here `u = +Z` and `v = +Y × +Z = +X`, so the rect spans x 700–900 and z 100–300 in the plane y = 0.

#### `hexagon`

A regular hexagon.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `pos` | Centre | Finite |
| `start` | Direction from the centre to vertex v0; fixes the rotation about the normal | Unit vector, perpendicular to `dir` |
| `dir` | Normal | Unit vector, any direction |
| `size/@l` | Circumradius | At least `MIN_EXTENT` |

The sign of `dir` has no effect on the hexagon's shape; it is preserved for future use.

#### `circle`

| Field | Meaning | Constraints |
| --- | --- | --- |
| `pos` | Centre | Finite |
| `dir` | Normal of the circle's plane | `+X`, `+Y` or `+Z` |
| `size/@l` | Radius | At least `MIN_EXTENT` |

The circle is drawn as a regular 24-gon whose first vertex lies in the canonical start direction (Section 5.8), proceeding counter-clockwise about `dir`.

```xml
<element variety="circle" uid="" specifier="0">
  <pos x="459.72162" y="0" z="244.87115"/>
  <start x="0" y="0" z="0"/>
  <end x="0" y="0" z="0"/>
  <dir x="0" y="1" z="0"/>
  <size l="57.84457" w="0" h="0"/>
</element>
```

### 6.3 Non-planar shapes

#### `helix`

| Field | Meaning | Constraints |
| --- | --- | --- |
| `pos` | Centre of the base circle, on the axis | Finite |
| `dir` | Axis direction: the way the helix rises | `+X`, `+Y` or `+Z` |
| `size/@l` | Radius | At least `MIN_EXTENT` |
| `size/@h` | Height: the rise from the first point to the last | At least `MIN_EXTENT` |
| `@specifier` | Handedness with respect to `dir`: `0` right-handed, `1` left-handed | 0 or 1 |
| `start` | **Reserved** (phase) | MUST be zero |
| `size/@w` | **Reserved** (pitch) | MUST be zero |

The helix makes a whole number of turns, `NUMBER_OF_HELIX_WINDS`. This convention does not yet fix the value: the editor currently draws 3 turns, and a later convention may change it. The first point lies on the base circle in the canonical start direction (Section 5.8); the last point lies exactly `size/@h` above the first. Two helices with the same axis, radius and handedness, one stacked on the other, therefore join without a kink.

```xml
<element variety="helix" uid="" specifier="0">
  <pos x="396.3865" y="0" z="589.0807"/>
  <start x="0" y="0" z="0"/>
  <end x="0" y="0" z="0"/>
  <dir x="0" y="1" z="0"/>
  <size l="38.97389" w="0" h="75"/>
</element>
```

#### `sphere`

| Field | Meaning | Constraints |
| --- | --- | --- |
| `pos` | Centre | Finite |
| `dir` | Normal of the guide plane the sphere was drawn on | Unit vector; the editor writes `+X`, `+Y` or `+Z` |
| `size/@l` | Radius | At least `MIN_EXTENT` |

`dir` is recorded but not interpreted: it affects neither the sphere's geometry nor its appearance, and its sign is irrelevant. It is kept for future use and is validated like any significant field.

### 6.4 Symbols

#### `particle`

A sphere-like particle, optionally with a spin arrow through its centre.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `pos` | Centre | Finite |
| `size/@l` | Radius | At least `MIN_EXTENT` |
| `dir` | Spin direction, or `(0, 0, 0)` for a particle without spin | Exactly zero, or `±X`, `±Y` or `±Z` |
| `size/@h` | Shaft length of the spin arrow: always 6 × radius | Informative; ignored on read |
| `@specifier` | Planes of the spin arrow's head blades (table below) | 0–2 |

| `@specifier` | Spin along ±X | Spin along ±Y | Spin along ±Z |
| --- | --- | --- | --- |
| 0 | XY plane | XY plane | XZ plane |
| 1 | XY plane | XY plane | YZ plane |
| 2 | XZ plane | XY plane | YZ plane |

The sign of `dir` is significant: it is the direction the spin arrow points.

#### `normal_arrow`

An arrow perpendicular to a guide plane, touching the plane at `pos`.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `pos` | Point on the guide plane | Finite |
| `dir` | Direction the arrowhead points. The guide plane's normal is `abs(dir)`; the plane passes through `pos` | `±X`, `±Y` or `±Z` |
| `@specifier` | Side of the guide plane: `0` the side its positive normal points to, `1` the other side ("out of plane") | 0 or 1 |
| `size/@l` | Shaft length | At least `MIN_EXTENT` |

The arrow touches the plane at its tail when it points away from the plane, and at its head when it points towards it. On a horizontal guide plane (normal `+Y`), the four combinations are:

| Use | `dir` | `@specifier` | Drawn |
| --- | --- | --- | --- |
| Positive, e.g. magnetic spin | `(0, 1, 0)` | 0 | Above the plane, pointing up |
| Negative alignment | `(0, −1, 0)` | 0 | Above the plane, pointing down to it |
| Negative, out of plane | `(0, −1, 0)` | 1 | Below the plane, pointing down |
| Positive, out of plane | `(0, 1, 0)` | 1 | Below the plane, pointing up to it |

---

## 7. Bodies

A body is a solid derived from one or more elements, which it references by `uid` in its `<genesis>` children. A body's own `uid` is empty.

#### `cuboid`

A rect extruded along its normal.

| Field | Meaning | Constraints |
| --- | --- | --- |
| `genesis` | The `uid` of the base rect | Exactly one entry, referencing a rect in the same file |
| `size/@h` | Extrusion height along the base rect's normal; a negative value extrudes against it | Finite |

All other fields are unused.

```xml
<body variety="cuboid" uid="" specifier="0">
  <genesis>647</genesis>
  <pos x="0" y="0" z="0"/>
  <start x="0" y="0" z="0"/>
  <end x="0" y="0" z="0"/>
  <dir x="0" y="0" z="0"/>
  <size l="0" w="0" h="150"/>
</body>
```

A cuboid whose base rect is unreadable is omitted with it (Section 5.5).

Whether a cuboid of zero height is degenerate under `MIN_EXTENT` is not yet decided in this convention.

---

## 8. Conformance

A **conforming file** is valid against the XSD for its schema version (Appendix A) and satisfies every rule of the convention it declares.

A **conforming writer**:

- writes every significant field within its constraints, every unused field as zero (or empty), and every reserved field as zero;
- writes only conforming elements, omitting any that fail validation (Section 5.5);
- declares the convention it follows in `<format>`, and the matching XSD in `<schema>`.

A **conforming reader**:

- rejects files with an unsupported schema or convention, or a mismatched `schema/@href`;
- interprets every significant field as specified and ignores unused fields;
- omits elements that violate any constraint (including non-zero reserved fields), all but the first of any elements sharing a `uid`, and bodies that depend on omitted elements, without rejecting the file (Section 5.5).

A writer's and a reader's checks MUST agree: anything a conforming writer writes, a conforming reader accepts.

---

## 9. Version history

**2.1.9** – the first published convention of schema 2.1. Earlier conventions were used only during development and are not supported.

Later changes are recorded in the [changelog](../../CHANGELOG.md).

---

## Appendix A – XSD

The XSD for schema 2.1 is in this repository at [`schema/v2.1.xsd`](../../schema/v2.1.xsd), an identical copy of the original at `https://superlattix.com/schema/v2.1.xsd`.

---

## Appendix B – Constants

| Constant | Value | Defined in | Used by |
| --- | --- | --- | --- |
| `MIN_EXTENT` | 0.1 | Section 5.2 | All varieties |
| `DIR_TOL` | 1 × 10⁻⁴ | Section 5.2 | Directions, axis snapping |
| `PLANE_TOLERANCE` | 0.001 | Section 5.2 | Points in a guide plane |
| `HELIX_PHASE` | 0 rad | Section 5.8 | Helix, circle |
| `NUMBER_OF_HELIX_WINDS` | Whole number, not yet fixed (the editor draws 3) | Section 6.3 | Helix |
| Circle polygon vertices | 24 | Section 6.2 | Circle (informative) |
| Spin shaft ratio | 6 | Section 6.4 | Particle (informative) |
| Wave line periods | 1–255 | Section 6.1 | Wave line |

---

© 2026 Superlattix. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
