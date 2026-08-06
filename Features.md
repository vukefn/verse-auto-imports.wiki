# Features

This page provides detailed explanations of all Verse Auto Imports features.

## Table of Contents

- [Automatic Import Detection](#automatic-import-detection)
- [Asset Class Name Detection](#asset-class-name-detection)
- [Legacy UEFN Project Structure Support](#legacy-uefn-project-structure-support)
- [Multi-Option Quick Fixes](#multi-option-quick-fixes)
- [Auto-Import Debouncing](#auto-import-debouncing)
- [Path Conversion](#path-conversion)
- [Manual Import Control](#manual-import-control)
- [Import Location Control](#import-location-control)
- [Command Palette](#command-palette)
- [Ambiguous Import Handling](#ambiguous-import-handling)
- [Experimental Features](#experimental-features)
- [Path Tree Caching](#path-tree-caching)

---

## Automatic Import Detection

When you use an identifier that needs an import, like `player` or `creative_device`, the Verse compiler shows an error. The extension:

1. **Detects** the error pattern
2. **Extracts** the required import information
3. **Adds** the import automatically or **shows quick fix options**

---

## Asset Class Name Detection

The extension automatically detects asset class names from your project's `Assets.digest.verse` file to provide accurate import suggestions.

### How It Works

When UEFN builds your project, it generates an `Assets.digest.verse` file containing all asset class definitions. The extension:

1. Parses this file to extract class name mappings
2. Corrects import suggestions when a class name exists in the asset digest
3. For example: If you use `my_texture` and it's defined in `Ake.UI.UI_UMG.my_texture`, the extension correctly suggests importing `Ake.UI` rather than `Ake.UI.UI_UMG`

### Automatic Updates

A file watcher monitors your `Assets.digest.verse` file and re-parses it when it changes, is created, or is deleted — so editing an asset in UEFN keeps working for the rest of the session, and opening VS Code before UEFN has generated the digest still picks it up once it appears.

Changes to the `.uefnproject` file refresh the asset names as well, so a renamed or switched project does not answer from the previous project's assets.

---

## Legacy UEFN Project Structure Support

The extension supports both current and legacy UEFN folder structures:

- Automatically detects your project layout
- Searches up to 5 parent directories for `.uefnproject` files
- Handles nested Content folders under `Plugins/<ProjectName>/Content`

This ensures compatibility with older UEFN projects that may have different directory structures.

---

## Multi-Option Quick Fixes

When VS Code encounters ambiguous identifiers, you get **multiple import options**:

```verse
// When you type this:
MyComponent : some_component = some_component{}

// And VS Code shows: "Did you mean any of: GameFramework.some_component, UI.Components.some_component"
// You'll see quick fix options:
// Add import: using { GameFramework } (some_component from GameFramework)
// Add import: using { UI.Components } (some_component from UI.Components)
```

**How to use:**

1. Hover over the error (red squiggly line)
2. Click the lightbulb or press `Ctrl+.`
3. Choose the import option you want

---

## Auto-Import Debouncing

Auto-imports wait for you to stop typing before triggering:

- **Default delay:** 3 seconds (3000ms)
- **Configurable:** Adjust to your preference
- **Smart debouncing:** Timer resets when you continue typing

This prevents distracting import suggestions while you're actively coding. The extension waits for the configured duration after your last keystroke before analyzing and auto-importing.

**To customize the delay:**

```json
{
    "verseAutoImports.general.autoImportDebounceDelay": 5000
}
```

**How it works:**

1. You type code that needs an import
2. Each keystroke cancels any pending auto-import
3. When you stop typing for 3 seconds (configurable)
4. Only then does the auto-import trigger

---

## Path Conversion

Converting imports between relative and absolute form, dot notation, module detection and the CodeLens settings are on the [Path Conversion](Path-Conversion) page.

---

## Manual Import Control

Prefer manual control? Disable auto-import and use quick fixes:

```json
{ "verseAutoImports.general.autoImport": false }
```

Then use `Ctrl+.` on any error to see import options.

---

## Import Location Control

**Preserved Locations (Default):** Keep existing imports where they are, add new ones at top

```json
{ "verseAutoImports.behavior.preserveImportLocations": true }
```

**Consolidated Imports:** All imports moved to the top, sorted alphabetically

```json
{ "verseAutoImports.behavior.preserveImportLocations": false }
```

### Import Order Is Semantic

Verse resolves `using` statements top-down, so a dotted local import such as `using { Economy.Shop }` needs its first segment (`Economy`) already in scope, which a bare import like `using { Features }` provides. Plain alphabetical sorting would place `Economy.Shop` first and reintroduce the "Unknown identifier" error the import was meant to fix.

With `behavior.sortImportsAlphabetically` enabled (the default), sorting is therefore **rank-based** rather than purely alphabetical:

1. Absolute paths, alphabetically
2. Bare local imports, keeping their original relative order
3. Dotted local imports, alphabetically

A new import is ranked against the whole file, not against one block, so it lands in the group the file's ordering calls for rather than always the first group. With sorting disabled, order is left untouched and new imports are appended after the last group.

### Comments Are Respected

A `using` statement inside a `<# ... #>` block comment is ignored by every import operation, so a deliberately disabled import stays disabled: it is not counted as already present, not hoisted by **Optimize Imports**, and never written into. Nested block comments and the indented `<#>` form are handled, and a `<#` inside a `#` line comment does not open one.

Files saved with Windows line endings keep them. Imports, the blank line after the import block, and the document body are all written with the line ending the file already uses.

---

## Command Palette

Every command, its ID, and a keybinding example are on the [Commands](Commands) page. The toggles among them are also reachable from the [Status Bar Menu](Status-Bar-Menu).

---

## Ambiguous Import Handling

Configure preferred modules for classes that exist in multiple places:

```json
{
    "verseAutoImports.behavior.ambiguousImports": {
        "vector3": "/UnrealEngine.com/Temporary/SpatialMath",
        "vector2": "/UnrealEngine.com/Temporary/SpatialMath",
        "rotation": "/UnrealEngine.com/Temporary/SpatialMath"
    }
}
```

---

## Experimental Features

**Digest-Based Suggestions** (opt-in): Enhanced suggestions based on official Verse API documentation

```json
{
    "verseAutoImports.experimental.useDigestFiles": true,
    "verseAutoImports.experimental.unknownIdentifierResolution": "digest_and_inference"
}
```

> **Note:** These features are experimental and may not always provide accurate suggestions.

---

## Path Tree Caching

What the cache holds, how it invalidates, and the commands that manage it are on the [Path Tree Caching](Path-Tree-Caching) page.
