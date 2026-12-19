# Anatomino: models adapted from Z-Anatomy

These are the 3D models that [Anatomino](https://anatomino.com) derived from
[Z-Anatomy - The libre 3D atlas of anatomy](https://github.com/Z-Anatomy/Models-of-human-anatomy)
by Gauthier Kervyn, Marcin Zielinski et al. They are shared under the same license as the original,
[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

## What was changed

- Curves (tubes) converted to triangle meshes; objects aligned to the BodyParts3D skeleton used by Anatomino
  with a similarity transform (scale and translation) estimated on matching bones; some packs locally refined.
- Small branches of the same vessel or nerve merged into one structure; each mesh named with an Anatomino id
  (see `structures.csv`, with the Latin name following the Terminologia Anatomica and the original Z-Anatomy object).
- Lymph nodes replaced by bean-shaped nodes of typical adult size at the Z-Anatomy positions; lymph vessels,
  trunks and ducts made for Anatomino along their course (Gray's Anatomy, 1918, public domain), on the BodyParts3D
  and Z-Anatomy models. These are included here as well.
- Not included: structures that come from BodyParts3D (CC BY 4.0) or from the Human Reference Atlas (CC BY 4.0),
  and the Z-Anatomy kidney and inner ear (non-commercial licenses), which Anatomino does not use.

## Packs

| Pack | Structures | Scope |
| --- | --- | --- |
| `ligaments-za-male` | 313 | whole pack |
| `ligaments-been-male` | 10 | whole pack |
| `muscles-za-male` | 16 | Z-Anatomy structures only |
| `muscles-been-male` | 4 | whole pack |
| `tendons-za-male` | 64 | whole pack |
| `tendons-been-male` | 60 | whole pack |
| `vessels-bp3d-male` | 222 | Z-Anatomy structures only |
| `nerves-bp3d-male` | 177 | Z-Anatomy structures only |
| `nerves-been-male` | 28 | whole pack |
| `lymph-za-male` | 172 | whole pack |
| `lymph-za-female` | 19 | whole pack |

Format: glTF 2.0 binary (`.glb`), full detail, no compression. Units: meter, y up, +z anterior, feet at y = 0.
Each node carries the id of one structure.

## Attribution

When you use these models, keep this notice:

> Z-Anatomy (Gauthier Kervyn, Marcin Zielinski et al., https://github.com/Z-Anatomy), licensed under CC BY-SA 4.0,
> based on BodyParts3D (The Database Center for Life Science). Adapted by Anatomino (MGGR), https://anatomino.com.

Adaptations of these models must be shared under CC BY-SA 4.0 (or a compatible license).
