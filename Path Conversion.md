# Path Conversion

Convert between relative and absolute import paths with a single click:

```verse
// Before: relative import
using { Textures }

// After: absolute path import
using { /creator@fortnite.com/MyProject/ProjectFiles/Textures }
```

## Table of Contents

- [How It Works](#how-it-works)
- [Dot Notation Support](#dot-notation-support)
- [Module Detection](#module-detection)
- [Digest Modules](#digest-modules)
- [Settings](#settings)
- [Disabling Path Conversion](#disabling-path-conversion)

---

## How It Works

1. Hover over any import statement line
2. Click "Use absolute path" or "Use relative path" that appears above the import
3. For ambiguous modules (found in multiple locations), choose from a list
4. Or use "Use absolute paths for all" to convert all imports at once

The extension automatically detects your project's Verse path from the `.uefnproject` file.

Each of these actions is also a command; see [Path Conversion commands](Commands#path-conversion).

---

## Dot Notation Support

The extension properly handles Verse's dot notation for nested modules:

- `using { HUD.Textures }` searches for `Textures` module in `HUD` folder
- `using { UI.Components.Button }` searches for `Button` in `UI/Components` path
- Converts to full paths like `/creator@fortnite.com/Project/HUD/Textures`

---

## Module Detection

The extension finds both:

- **Implicit modules**: Every folder in Content/ is automatically a module
- **Explicit modules**: Code-defined using `ModuleName := module:` syntax

Resolution is backed by the [Path Tree Caching](Path-Tree-Caching) layer, which is why conversion stays fast in large projects.

---

## Digest Modules

The extension skips digest modules that are already in their correct form:

- `/Fortnite.com/` modules (e.g., `/Fortnite.com/Devices`)
- `/UnrealEngine.com/` modules (e.g., `/UnrealEngine.com/Temporary/SpatialMath`)
- `/Verse.org/` modules (e.g., `/Verse.org/Simulation`)

These modules won't show the conversion CodeLens as they don't need to be converted.

---

## Settings

Four settings govern this feature. See [Configuration](Configuration#path-conversion) for the full reference.

| Setting | Default | Effect |
|---------|---------|--------|
| `pathConversion.enableCodeLens` | `true` | Whether the conversion actions appear at all |
| `pathConversion.codeLensVisibility` | `"hover"` | `"hover"` shows them only while hovering; `"always"` keeps them visible |
| `pathConversion.codeLensHideDelay` | `1000` | Milliseconds before hiding after the cursor leaves, in hover mode |
| `pathConversion.scanDepth` | `5` | Maximum directory depth searched when detecting ambiguous module locations |

If a module isn't found, raising `scanDepth` is the first thing to try — see [Troubleshooting](Troubleshooting#path-conversion-issues).

---

## Disabling Path Conversion

If you prefer not to see the path conversion options when hovering:

1. Open the [Status Bar Menu](Status-Bar-Menu) (click "Verse Auto Imports" in the status bar)
2. Toggle "Path Conversion Helper" off
3. Or search for "Path Conversion" in VS Code settings (`Ctrl+,`)
