# Maya Naming Toolkit v1.1.0

![Maya Naming Toolkit interface](assets/image/MayaNamingThumbnail.png)

A compact MEL utility for Autodesk Maya that applies and audits production naming conventions before assets move to rigging, lookdev, export, or game-engine pipelines.

## What it does

- Assigns `SM_` to static meshes and `SK_` to meshes detected through `skinCluster` history.
- Assigns `M_` to materials and `T_` to texture file nodes. Existing `MI_` material-instance names are preserved.
- Sanitizes selected or all transform names by replacing spaces, hyphens, periods, and colons with underscores.
- Validates scene naming without changing the scene, then presents an easy-to-scan report.
- Provides **Validate and Fix** for a complete pass in one Maya Undo step.

Default Maya materials and intermediate mesh shapes are excluded from the checks.

## Naming rules

| Asset | Prefix | Example |
| --- | --- | --- |
| Static mesh | `SM_` | `SM_Chair_Wood` |
| Skinned mesh | `SK_` | `SK_Character_Body` |
| Material | `M_` | `M_Metal` |
| Material instance | `MI_` | `MI_Metal_Worn` |
| Texture file node | `T_` | `T_Wall_BaseColor` |

The expected convention is `Prefix_BaseName_Suffix`, using underscores as separators.

## Install

1. Download or clone this repository.
2. In Maya, open **Script Editor** and select a MEL tab.
3. Paste the content of [`Maya_Naming_Toolkit.mel`](Maya_Naming_Toolkit.mel) and run it.
4. The toolkit window opens automatically. Add the command to a shelf button if you use it regularly.

## Workflow

1. Use **Validate Naming** to review a scene safely.
2. Use the individual prefix or cleanup actions when you want precise control.
3. Use **Validate and Fix Naming** for a full convention pass; undo it with one Maya Undo if needed.

## Portfolio notes

The script is deliberately split into small procedures for prefixing, sanitizing, validation, reporting, and UI. This keeps the tool readable and makes it easy to extend with conventions such as `GRP_`, `JNT_`, or `CTRL_`.

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

Released under the [MIT License](LICENSE).
