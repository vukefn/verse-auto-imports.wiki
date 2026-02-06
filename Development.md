# Development

This page covers development tasks for maintaining the Verse Auto Imports extension.

## Table of Contents

- [Updating Digest Files](#updating-digest-files)
- [Building the Extension](#building-the-extension)
- [Testing](#testing)
- [Publishing](#publishing)

---

## Updating Digest Files

Digest files contain the official Verse API documentation from Epic Games. These files need to be updated when a new UEFN version is released to ensure the extension has the latest API information.

### Source Files

The raw digest files are located in:
```
src/utils/
  Fortnite.digest.verse
  UnrealEngine.digest.verse
  Verse.digest.verse
```

### Pre-compiled JSON Files

At build time, the digest files are parsed into JSON format for faster runtime loading:
```
src/data/
  Fortnite.digest.json
  UnrealEngine.digest.json
  Verse.digest.json
```

### Where to Find Digest Files

Digest files are generated when you build a UEFN project. They are stored in your local AppData:

```
%LOCALAPPDATA%\UnrealEditorFortnite\Saved\VerseProject\<ProjectName>\
  Fortnite\Fortnite.digest.verse
  UnrealEngine\UnrealEngine.digest.verse
  Verse\Verse.digest.verse
```

Example paths:
```
C:\Users\<username>\AppData\Local\UnrealEditorFortnite\Saved\VerseProject\MyProject\Fortnite\Fortnite.digest.verse
C:\Users\<username>\AppData\Local\UnrealEditorFortnite\Saved\VerseProject\MyProject\UnrealEngine\UnrealEngine.digest.verse
C:\Users\<username>\AppData\Local\UnrealEditorFortnite\Saved\VerseProject\MyProject\Verse\Verse.digest.verse
```

**Community Resource:** The [vz-creates/uefn](https://github.com/vz-creates/uefn) repository maintains updated digest files for each UEFN release. This is the recommended source for getting the latest digest files without needing to build a project yourself.

### Steps to Update Digest Files

1. **Get the new digest files**

   **Option A: From vz-creates/uefn repository (recommended)**

   Download the latest digest files from [github.com/vz-creates/uefn](https://github.com/vz-creates/uefn)

   **Option B: From your UEFN project AppData**

   After building your project in UEFN, find the digest files in:
   ```
   %LOCALAPPDATA%\UnrealEditorFortnite\Saved\VerseProject\<ProjectName>\
   ```

2. **Replace the source files**

   Copy the new `.verse` digest files to `src/utils/`:
   ```bash
   # Example (adjust paths as needed)
   cp /path/to/new/Fortnite.digest.verse src/utils/
   cp /path/to/new/UnrealEngine.digest.verse src/utils/
   cp /path/to/new/Verse.digest.verse src/utils/
   ```

3. **Parse the digest files to JSON**

   Run the parse script to generate the pre-compiled JSON files:
   ```bash
   npm run parse-digest
   ```

   This will output:
   ```
   Parsing Verse digest files...
     Source: src/utils
     Output: src/data

     Parsing Fortnite.digest.verse...
       -> Fortnite.digest.json
          1234 entries, 56 modules
          Build: ++Fortnite+Release-XX.XX-CL-XXXXXXXX
     ...

   Done! Total: XXXX entries parsed
   ```

4. **Verify the changes**

   Check that the JSON files were updated:
   ```bash
   ls -la src/data/*.json
   ```

   Review the generated JSON to ensure it parsed correctly.

5. **Test the extension**

   - Press F5 to launch the Extension Development Host
   - Open a `.verse` file
   - Test that digest-based suggestions work correctly

6. **Commit the changes**

   ```bash
   git add src/utils/*.verse src/data/*.json
   git commit -m "chore: update digest files to build XX.XX"
   ```

### Automatic Parsing During Build

The `npm run vscode:prepublish` script automatically runs `parse-digest` before packaging:

```json
{
  "scripts": {
    "vscode:prepublish": "npm run parse-digest && npm run compile"
  }
}
```

This ensures the JSON files are always up-to-date when publishing the extension.

### Digest File Format

The source `.verse` files follow the standard Verse syntax with special comments:

```verse
# Module import path: /Fortnite.com/Devices

creative_device<public> := class<concrete>(creative_object_interface):
    # Device that can be placed in a level
    ...
```

The parser extracts:
- Module paths from `# Module import path:` comments
- Class, struct, interface, enum declarations
- Function and variable declarations
- Only `<public>` declarations are included

---

## Building the Extension

### Development Build

```bash
npm run compile        # One-time compile
npm run watch         # Watch mode for development
```

### Production Build

```bash
npm run vscode:prepublish   # Full build with digest parsing
```

---

## Testing

### Manual Testing

1. Press F5 in VS Code to launch the Extension Development Host
2. Open a UEFN project with `.verse` files
3. Test:
   - Auto-import triggers correctly
   - Quick fixes appear for ambiguous imports
   - Path conversion CodeLens works
   - Digest-based suggestions (if enabled)

### Pre-publish Validation

```bash
node final-pre-publish-test.js
```

This validates:
- Multi-option parsing edge cases
- Namespace extraction logic
- Configuration defaults
- TypeScript compilation

---

## Publishing

### Create VSIX Package

```bash
vsce package
```

This creates a `.vsix` file that can be:
- Installed locally via `Extensions: Install from VSIX...`
- Uploaded to the VS Code Marketplace

### Publish to Marketplace

```bash
vsce publish
```

Requires authentication with a Personal Access Token (PAT) from Azure DevOps.

### Version Bumping

Update version in `package.json` before publishing:
```json
{
  "version": "0.7.0"
}
```

Update `CHANGELOG.md` with release notes following the Keep a Changelog format.
