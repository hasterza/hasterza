<p align="center">
  <img src="branding/hasterza-mark-dark-bg.svg" width="96" alt="Hasterza">
</p>

<h1 align="center">HASTERZA</h1>

<p align="center"><em>A real-time 3D engine built on Vulkan and hardware ray tracing.</em></p>

---

## The name

**Hasterza** (*ḫa-aš-te-er-za*) is the Hittite word for **star**, written in Anatolia
in the second millennium BC. It shares an Indo-European root with Greek *astēr*,
Latin *stella*, Persian *sitāre* and English *star* — and the sense underneath all
of them is *the burning, shining thing*.

It seemed like the right name for a renderer.

## Status

Hasterza is in **active development and not yet released**. The engine is
closed source; this repository is the project's public home — releases,
documentation and issue tracking will live here.

There is no public build yet. Stars and watches are welcome if you want to know
when there is one.

## What it is

- **Renderer** — Vulkan 1.3 with two paths: a full path tracer and a hybrid
  raster G-buffer + ray-query pipeline. ReSTIR DI/GI, DDGI, SHaRC, volumetrics,
  RTX Mega Geometry, DLSS Super Resolution / Ray Reconstruction / Frame Generation.
- **Simulation** — a 6-DOF rigid body engine with a GPU-resident path that scales
  to a million bodies, plus XPBD cloth, fluids (FLIP/SPH), and structural
  destruction.
- **Editor** — scene authoring, prefabs with sparse overrides, materials and VFX
  node graphs, animation (blend / state machine / IK / retarget), navigation and
  behaviour trees, and a UI designer.
- **Content** — glTF, FBX, USD, Unreal `.umap` and Substance `.sbsar` import;
  terrain, procedural vegetation, spectral ocean, and geospatial digital twins.

*Everything above is implemented and running; none of it is finished. Specifics
will be documented as the project approaches release.*

## Documentation

Coming with the first public build.

## Contact

- Web — <https://hasterza.com>
- Mail — hello@hasterza.com

---

## Trademark and licence

**HASTERZA™** — trademark application filed with the Turkish Patent and Trademark
Office (TÜRKPATENT) in Nice classes 9, 41 and 42.

The Hasterza engine, editor and tools are proprietary software. No licence to use,
copy, modify or distribute is granted by this repository. The name, logo and
associated marks may not be used without written permission.

© 2026 Haluk Oral. All rights reserved.
