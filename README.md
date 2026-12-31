# Eye materials

The white, iris, cornea and tears of a human eye, for Blender and Cycles.

![Close-ups of a brown eye and a blue-grey eye](images/preview.jpg)

- **Five materials:** Eye white, Iris, Cornea, Pupil and Tear film
- **Irises from dark brown to pale blue,** with green
- **No image files**
- **CC0:** free for anything, with no credit needed

## How to use it

Link the materials from `Eye materials.blend`. They're made for [Human eye](https://github.com/StoryUniverseStudio/human-eye): Eye white goes in its Sclera slot, Pupil in Pupil material, and Tear film in the Water slot of Tear line.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human head](https://github.com/StoryUniverseStudio/human-head), which puts them all together.

## Settings

These are custom properties on the object, from 0 to 1.

| Property | What it does | A good start |
|---|---|---|
| Eye tone | Pale blue to dark brown | 0.55 |
| Eye green | How green it is | 0 |
| Veins | Red veins in the white | 0.4 |

## Where it comes from

It was made by eye, from general knowledge of eyes.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** updated to the newest asset format. The Blender file is the same. The script that makes it is now in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring)
- **1.0.0:** first version
