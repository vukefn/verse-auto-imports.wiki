# Configuration

Settings are organized into logical sections for easier navigation. Access via `Ctrl+,` and search "Verse Auto Imports".

## Table of Contents

- [General Settings](#general-settings)
- [Import Behavior](#import-behavior)
- [Quick Fix Settings](#quick-fix-settings)
- [Path Conversion](#path-conversion)
- [Experimental Features](#experimental-features)
- [Cache Settings](#cache-settings)
- [Full Configuration Reference](#full-configuration-reference)

---

## General Settings

Core functionality settings:

| Setting | Default | Description |
|---------|---------|-------------|
| `general.autoImport` | `true` | Enable/disable automatic importing |
| `general.autoImportDebounceDelay` | `3000` | Debounce delay (ms) - waits this long after you stop typing before auto-importing |
| `general.diagnosticDelay` | `1000` | [Deprecated - use autoImportDebounceDelay] Delay (ms) before processing errors |

---

## Import Behavior

Control how imports are handled:

| Setting | Default | Description |
|---------|---------|-------------|
| `behavior.importSyntax` | `"curly"` | Use `using { /Path }` or `using. /Path` |
| `behavior.preserveImportLocations` | `true` | Keep existing imports where they are |
| `behavior.sortImportsAlphabetically` | `true` | Sort imports by rank (absolute paths, then bare local, then dotted local) rather than plain alphabetical order, because Verse import order is semantic |
| `behavior.importGrouping` | `"none"` | Group digest vs local imports |
| `behavior.emptyLinesAfterImports` | `1` | Number of empty lines after imports (-1 to 5; `-1` leaves the existing spacing untouched) |
| `behavior.multiOptionStrategy` | `"quickfix"` | How to handle multiple import options |
| `behavior.ambiguousImports` | `{...}` | Preferred paths for ambiguous classes |
| `behavior.digestImportPrefixes` | `[...]` | Path prefixes that identify digest imports |

### Import Grouping Options

Control how imports are organized and grouped:

```json
{
    "verseAutoImports.behavior.importGrouping": "none"
}
```

| Value | Description |
|-------|-------------|
| `"none"` | All imports are mixed together (default) |
| `"digestFirst"` | Digest imports first, then local imports with a blank line separator |
| `"localFirst"` | Local imports first, then digest imports with a blank line separator |

Example with `"digestFirst"`:

```verse
using { /Fortnite.com/Devices }
using { /UnrealEngine.com/Temporary/SpatialMath }
using { /Verse.org/Simulation }

using { Utils }
using { Components.PlayerManager }
```

### Empty Lines After Imports

Control the spacing between imports and code:

```json
{
    "verseAutoImports.behavior.emptyLinesAfterImports": 1
}
```

| Value | Description |
|-------|-------------|
| `-1` | Leave the spacing after the imports exactly as you wrote it |
| `0` | No empty line between imports and code |
| `1` | One empty line (default, recommended) |
| `2-5` | Multiple empty lines for additional visual separation |

At `0` the extension deletes the empty lines after your imports; use `-1` if what you want is for it to stop adjusting the spacing at all.

Every value except `-1` is automatically applied:
- When saving files
- When adding new imports (auto-import or quick fix)
- When running "Optimize Imports" command

### Multi-Option Strategies

```json
{
    "verseAutoImports.behavior.multiOptionStrategy": "quickfix"
}
```

| Value | Description |
|-------|-------------|
| `"quickfix"` | Show quick fix menu (recommended) |
| `"auto_shortest"` | Automatically choose shortest path |
| `"auto_first"` | Automatically choose first option |
| `"disabled"` | Ignore multi-option scenarios |

---

## Quick Fix Settings

Quick fix menu customization:

| Setting | Default | Description |
|---------|---------|-------------|
| `quickFix.sortAlphabetically` | `false` | Sort quick fix options alphabetically |
| `quickFix.showDescriptions` | `false` | Show descriptions in quick fix menu |

---

## Path Conversion

Absolute/relative path conversion settings:

| Setting | Default | Description |
|---------|---------|-------------|
| `pathConversion.enableCodeLens` | `true` | Show CodeLens actions to convert paths |
| `pathConversion.codeLensVisibility` | `"hover"` | When to show CodeLens: `"hover"` or `"always"` |
| `pathConversion.codeLensHideDelay` | `1000` | Milliseconds before hiding CodeLens after leaving hover (hover mode). Accepts 500-10000 |
| `pathConversion.scanDepth` | `5` | Max directory depth for module scanning |

---

## Experimental Features

> **Warning:** These features are experimental and may not always provide accurate suggestions.

| Setting | Default | Description |
|---------|---------|-------------|
| `experimental.useDigestFiles` | `false` | Use digest files for suggestions |
| `experimental.unknownIdentifierResolution` | `"disabled"` | Resolution strategy for unknown IDs |

### Unknown Identifier Resolution Strategies

`useDigestFiles` enables digest lookup; this setting decides how far the extension goes when an identifier is not found in a compiler suggestion.

```json
{
    "verseAutoImports.experimental.unknownIdentifierResolution": "digest_only"
}
```

| Value | Description |
|-------|-------------|
| `"disabled"` | No unknown identifier resolution (default) |
| `"digest_only"` | Look the identifier up in the digest files only. The conservative choice: a suggestion is offered only when the identifier genuinely exists in the API surface |
| `"digest_and_inference"` | Digest lookup plus pattern-based guessing for identifiers the digests do not contain. Widest coverage, and the most likely to guess wrong |

---

## Cache Settings

Project path tree caching settings for faster module resolution:

| Setting | Default | Description |
|---------|---------|-------------|
| `cache.enableProjectCache` | `true` | Enable project path tree caching for faster module resolution |
| `cache.autoRebuildOnStartup` | `false` | Automatically rebuild cache on VS Code startup |
| `cache.watcherDebounceMs` | `500` | File watcher debounce delay (100-5000ms) |

### Cache Behavior

The cache stores parsed identifiers from all `.verse` files in your project:

```json
{
    "verseAutoImports.cache.enableProjectCache": true,
    "verseAutoImports.cache.autoRebuildOnStartup": false,
    "verseAutoImports.cache.watcherDebounceMs": 500
}
```

| Setting | Description |
|---------|-------------|
| `enableProjectCache` | When enabled, the extension builds and maintains a path tree of your project for faster lookups |
| `autoRebuildOnStartup` | Forces a full cache rebuild when VS Code starts (slower startup but ensures fresh cache) |
| `watcherDebounceMs` | How long to wait after file changes before updating the cache (prevents excessive updates during rapid saves) |

---

## Full Configuration Reference

All settings with their full paths:

```json
{
    "verseAutoImports.general.autoImport": true,
    "verseAutoImports.general.autoImportDebounceDelay": 3000,
    "verseAutoImports.general.diagnosticDelay": 1000,
    "verseAutoImports.behavior.importSyntax": "curly",
    "verseAutoImports.behavior.preserveImportLocations": true,
    "verseAutoImports.behavior.sortImportsAlphabetically": true,
    "verseAutoImports.behavior.importGrouping": "none",
    "verseAutoImports.behavior.emptyLinesAfterImports": 1,
    "verseAutoImports.behavior.multiOptionStrategy": "quickfix",
    "verseAutoImports.behavior.ambiguousImports": {
        "vector3": "/UnrealEngine.com/Temporary/SpatialMath",
        "vector2": "/UnrealEngine.com/Temporary/SpatialMath",
        "rotation": "/UnrealEngine.com/Temporary/SpatialMath"
    },
    "verseAutoImports.behavior.digestImportPrefixes": [
        "/Verse.org/",
        "/Fortnite.com/",
        "/UnrealEngine.com/"
    ],
    "verseAutoImports.quickFix.sortAlphabetically": false,
    "verseAutoImports.quickFix.showDescriptions": false,
    "verseAutoImports.pathConversion.enableCodeLens": true,
    "verseAutoImports.pathConversion.codeLensVisibility": "hover",
    "verseAutoImports.pathConversion.codeLensHideDelay": 1000,
    "verseAutoImports.pathConversion.scanDepth": 5,
    "verseAutoImports.experimental.useDigestFiles": false,
    "verseAutoImports.experimental.unknownIdentifierResolution": "disabled",
    "verseAutoImports.cache.enableProjectCache": true,
    "verseAutoImports.cache.autoRebuildOnStartup": false,
    "verseAutoImports.cache.watcherDebounceMs": 500
}
```
