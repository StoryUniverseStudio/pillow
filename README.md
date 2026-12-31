# Pillow

One adjustable pillow for Blender: a bed pillow in its case, a sham with a flat border, or a cushion.

![A white pillow, a slept-on blue pillow and a plaid sham](images/preview.jpg)

- **Soft shape:** pulled in at the corners, with wrinkles near the seams
- **Used:** give it a dent where a head has been, and let the ends droop
- **Pillowcase or sham:** an open hem at one end, or a flat border all round
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Pillow.blend`, or append the **Pillow** object to your scene. Select it and change the settings in its **Pillow** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Cover** goes with [Cotton fabric](https://github.com/StoryUniverseStudio/cotton-fabric).

It lies along X. The origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length | Along X |
| Width | Side to side |
| Fullness | At its thickest |
| Hem | The open end of the pillowcase, past the pillow |
| Flange | A flat border all round, as on a sham |
| Dent | Where a head has been |
| Wrinkles | Creases in the cloth |
| Droop | Lets the ends sink towards the bed |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Cover | The material |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "pillow:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Pillow | 760 mm × 508 mm × 153 mm | In a pillowcase |
| Pillow slept on | 760 mm × 508 mm × 142 mm | With a dent |
| Sham | 760 mm × 608 mm × 155 mm | With a border |
| Cushion 400 | 400 mm × 400 mm × 163 mm | Square |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

The sham follows the common 20 × 26 inch size with a 2 inch border. The rest was made by eye. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Cotton fabric](https://github.com/StoryUniverseStudio/cotton-fabric).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
