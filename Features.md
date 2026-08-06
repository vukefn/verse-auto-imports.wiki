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

Convert between relative and absolute import paths with a single click:

```verse
// Before: relative import
using { Textures }

// After: absolute path import
using { /creator@fortnite.com/MyProject/ProjectFiles/Textures }
```

**How it works:**

1. Hover over any import statement line
2. Click "Use absolute path" or "Use relative path" that appears above the import
3. For ambiguous modules (found in multiple locations), choose from a list
4. Or use "Use absolute paths for all" to convert all imports at once

The extension automatically detects your project's Verse path from the `.uefnproject` file.

### Dot Notation Support

The extension properly handles Verse's dot notation for nested modules:

- `using { HUD.Textures }` searches for `Textures` module in `HUD` folder
- `using { UI.Components.Button }` searches for `Button` in `UI/Components` path
- Converts to full paths like `/creator@fortnite.com/Project/HUD/Textures`

### Module Detection

The extension finds both:

- **Implicit modules**: Every folder in Content/ is automatically a module
- **Explicit modules**: Code-defined using `ModuleName := module:` syntax

### Digest Modules

The extension skips digest modules that are already in their correct form:

- `/Fortnite.com/` modules (e.g., `/Fortnite.com/Devices`)
- `/UnrealEngine.com/` modules (e.g., `/UnrealEngine.com/Temporary/SpatialMath`)
- `/Verse.org/` modules (e.g., `/Verse.org/Simulation`)

These modules won't show the conversion CodeLens as they don't need to be converted.

### Disabling Path Conversion

If you prefer not to see the path conversion options when hovering:

1. Open the Status Bar menu (click "Verse Auto Imports" in status bar)
2. Toggle "Path Conversion Helper" off
3. Or search for "Path Conversion" in VS Code settings (`Ctrl+,`)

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

Available commands (`Ctrl+Shift+P`). Every command is grouped under the **Verse Auto Imports** category, so typing that name lists all of them together. The command IDs are all `verseAutoImports.*` and are stable, so keybindings and tasks that reference them keep working across versions.

### Import Management

| Command | Description |
|---------|-------------|
| **Verse Auto Imports: Optimize Imports** | Sort and organize all imports in current file |
| **Verse Auto Imports: Add Import** | Add a specific import (used by quick fixes) |

### Path Conversion

| Command | Description |
|---------|-------------|
| **Verse Auto Imports: Use Absolute Path** | Convert a single import to absolute path format |
| **Verse Auto Imports: Use Absolute Paths for All** | Convert all relative imports to absolute paths |
| **Verse Auto Imports: Use Relative Path** | Convert a single import to relative path format |
| **Verse Auto Imports: Use Relative Paths for All** | Convert all absolute path imports to relative paths |

### Toggle Settings

| Command | Description |
|---------|-------------|
| **Verse Auto Imports: Toggle Auto Import** | Enable/disable automatic importing |
| **Verse Auto Imports: Toggle Preserve Import Locations** | Toggle between preserving or consolidating imports |
| **Verse Auto Imports: Toggle Import Syntax** | Switch between curly and dot import syntax |
| **Verse Auto Imports: Toggle Digest Files** | Enable/disable digest file lookup |
| **Verse Auto Imports: Toggle Path Conversion Helper** | Show/hide path conversion CodeLens |

### Auto Import Control

| Command | Description |
|---------|-------------|
| **Verse Auto Imports: Snooze Auto Import** | Pause auto-imports for 5 minutes |
| **Verse Auto Imports: Cancel Snooze** | Resume auto-imports before snooze expires |

A snooze is held **in memory only** and never writes to your settings. While one is active the status menu shows `Snoozed (M:SS)` on the Auto Import row. Reloading the window or restarting VS Code ends the snooze rather than extending it.

### Cache Management

| Command | Description |
|---------|-------------|
| **Verse Auto Imports: Rebuild Project Path Cache** | Force a complete cache rebuild |
| **Verse Auto Imports: Clear Project Path Cache** | Wipe the in-memory cache and its persisted copy without rebuilding, so the next lookup starts cold |
| **Verse Auto Imports: Show Cache Status** | View cache statistics and health |

### Utilities

| Command | Description |
|---------|-------------|
| **Verse Auto Imports: Show Quick Menu** | Open the status bar quick menu |
| **Verse Auto Imports: Export Debug Logs** | Export debug logs to a file for troubleshooting |
| **Verse Auto Imports: Capture Diagnostics Corpus** | Export the verbatim compiler diagnostics of open Verse files to JSON, for maintaining the message-format regression corpus |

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

The extension builds a path tree cache of your project's Verse declarations for fast import resolution. This happens automatically in the background.

### What Gets Cached

The cache scans all `.verse` files in your project and extracts:

- **Modules** - `ModuleName := module:`
- **Classes** - `ClassName := class(parent):`
- **Structs** - `StructName := struct:`
- **Interfaces** - `InterfaceName := interface:`
- **Enums** - `EnumName := enum:` or `enum<open>:`
- **Functions** - `FunctionName(params)<effects>:`
- **Extension Methods** - `(Type:type).MethodName(params):`
- **Variables** - `VariableName : type`

### Supported Specifiers

The parser correctly handles all Verse specifiers:

**Visibility specifiers:**
- `<public>`, `<protected>`, `<private>`, `<internal>`, `<scoped>`

**Type specifiers:**
- `<final>`, `<abstract>`, `<concrete>`, `<native>`, `<persistable>`, `<open>`, `<closed>`

**Effect specifiers:**
- `<transacts>`, `<decides>`, `<suspends>`, `<computes>`, `<converges>`

Multi-specifier declarations like `MyClass<native><public>` are fully supported.

### Cache Storage

The cache is stored in VS Code's workspace storage (`workspaceState`) and persists across sessions. The cache includes:

- All parsed identifiers with their full paths
- Source file locations for each declaration
- File index for quick lookups

### Automatic Invalidation

File watchers automatically update the cache when:

- A `.verse` file is modified
- A `.verse` file is created
- A `.verse` file is deleted

Changes are debounced (500ms) to avoid excessive updates during rapid saves.

### Manual Rebuild

To force a complete cache rebuild, use the Command Palette:

1. Press `Ctrl+Shift+P`
2. Search for "Verse Auto Imports: Rebuild Project Path Cache"
3. Wait for the rebuild to complete

### Cache Statistics

View cache statistics using the Command Palette:

1. Press `Ctrl+Shift+P`
2. Search for "Verse Auto Imports: Show Cache Status"
3. View module count, entry count, and cache age

Or view detailed logs in the Output panel:

1. Open Output panel (`Ctrl+Shift+U`)
2. Select "Verse Auto Imports" from the dropdown
3. Look for cache-related log entries
