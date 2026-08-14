# Abstract Scenic Collage

Transform real landscape photography into refined abstract scenic collage artwork with strong visual simplification, deliberate recomposition, and a warm editorial presentation.

`abstract-scenic-collage` is a reusable Codex Skill for turning uploaded scenery into an independent abstract artwork. It identifies the essential landscape structure, removes incidental photographic clutter, rebuilds the scene as large geometric and organic color masses, and places the result on a warm off-white background with clear negative space. The goal is a composed scenic collage, not a photo with a filter or paper texture layered on top.

This Codex Skill extracts the main scenic structure from a real photo, simplifies it into geometric and organic color masses, and recomposes the scene as a modern collage artwork on a warm off-white background.

## Examples

### Example 01

| Source | Result |
| --- | --- |
| ![](examples/01-source.jpg) | ![](examples/01-result.png) |

### Example 02

| Source | Result |
| --- | --- |
| ![](examples/02-source.jpg) | ![](examples/02-result.png) |

### Example 03

| Source | Result |
| --- | --- |
| ![](examples/03-source.jpg) | ![](examples/03-result.png) |

## What It Does

Abstract Scenic Collage turns scenic photos into standalone artwork. It prioritizes scenic extraction, simplification, recomposition, and visible negative space rather than applying a surface filter to the original image.

It works best for landscapes, villages, coastlines, mountains, rivers, parks, gardens, city views, and scenic travel photos.

## Visual Characteristics

- Fixed horizontal 3:2 output
- Warm off-white or cream background
- Visible breathing room around the scenic collage
- Strong abstraction and simplified scenic masses
- Flat geometric and organic color shapes
- Scene-specific outer silhouette
- Muted natural palette
- Minimal texture and no obvious cut-paper depth

## Installation

This repository is a standalone Codex Skill. Install it by placing the `abstract-scenic-collage` folder in a Codex-readable Skills directory, or install it from GitHub using Codex's Skill installation flow.

Repository:

```text
https://github.com/kiwi0419/abstract-scenic-collage
```

## Usage

Upload a landscape or scenic photo, then ask Codex to use the Skill:

```text
Use $abstract-scenic-collage on this uploaded landscape image.
Preserve the scenic identity and apply the skill's default visual treatment.
```

Or shorter:

```text
Use the abstract-scenic-collage skill to transform this uploaded landscape photo.
```

## Skill Structure

```text
abstract-scenic-collage/
├── SKILL.md
├── README.md
├── .gitignore
└── examples/
    ├── 01-source.jpg
    ├── 01-result.png
    ├── 02-source.jpg
    ├── 02-result.png
    ├── 03-source.jpg
    └── 03-result.png
```

## Notes / Limitations

- This Skill is intended for scenic image transformation, not portrait-first editing or photorealistic retouching.
- Human figures, if present, are simplified and kept subordinate to the scene unless the user asks otherwise.
- Results depend on the image generation model used by the host environment.

## License

No license has been selected yet. Choose a license before publishing if you want others to reuse or modify this Skill.
