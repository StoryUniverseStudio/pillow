# Pillow: notes for AI agents

One adjustable pillow for Blender: a bed pillow in its case, a sham with a flat border, or a cushion. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Pillow.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Pillow.blend", link=False) as (src, dst):
    dst.objects = ["Pillow"]
pillow = dst.objects[0]
bpy.context.scene.collection.objects.link(pillow)

modifier = pillow.modifiers["Pillow"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Dent"]).value = 0.8
getattr(modifier.properties.inputs, ids["Flange"]).value = 0.05
getattr(modifier.properties.inputs, ids["Hem"]).value = 0.0
pillow.update_tag()
```

## What to rely on

- **Origin:** underneath, in the middle. The open end of the case is towards +X.
- **Material slots:** `Cover`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **It doesn't press into what it lies on.** Lower it a little to look heavy.

## Change it

The script is `pillow/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render every ready-made one from above and from the side, at all three detail levels.
