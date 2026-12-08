# MergeConfigs

Small CLI and library to merge one base JSON file with one or more override JSON files. The merged result is written to `mergedOutput.json` by default.

## Features

✨ **New in v3.0.0**: Automatic merge statistics showing:

- Total keys in base file
- Properties actually changed per override file (skips identical values)
- Total properties modified
- Properties unchanged from base

## Requirements

- Node.js 14+

## Installation

```bash
npm install
```

## CLI Usage

From the project root:

```bash
node src/index.js <base.json> <override1.json> [override2.json ...] [options]
```

### Options

- `--output, -o <file>` - Specify custom output file path (default: `mergedOutput.json`)
- `--lock-base, -l` - Keep top-level keys from the base file; overrides may only add new top-level keys
- `--help, -h` - Show help message

### Examples

```bash
# Default output to mergedOutput.json
node src/index.js base.json file1000.json file2000.json

# Custom output file
node src/index.js base.json file1000.json file2000.json -o result.json

# Using --output flag
node src/index.js base.json override1.json override2.json --output custom.json

# Preserve top-level base keys
node src/merger.js base.json override1.json --lock-base
```

Example (Windows PowerShell / CMD):

```powershell
node src\index.js configs\base.json configs\override.prod.json -o final.json
```

### Example Output

```
==================================================
MERGE STATISTICS
==================================================

Base file: base.json
  Total keys: 6

Override files:
  file1000.json: 0 properties changed
  file2000.json: 17 properties changed

Total properties changed: 4
Properties unchanged from base: 2
==================================================

✓ Configs merged successfully -> mergedOutput.json
```

**Note:** The statistics only count properties that actually changed. If an override file has the same value as the base file, it's not counted as a change.

Exit codes:

- 0 — success
- 1 — runtime error
- 2 — missing files / invalid usage

## Programmatic API

Require and call the merge function from code:

```javascript
const { mergeConfigs } = require("./src/function");

(async () => {
	const merged = await mergeConfigs("path/to/base.json", ["path/to/override1.json", "path/to/override2.json"], {
		write: true,
		outputPath: "custom-output.json",
		showStats: true, // Set to false to disable statistics
		lockBase: false, // Set true to preserve top-level base keys
	});
	console.log(merged);
})();
```

### Options

- `write` (boolean, default: `true`) - Whether to write the output file
- `outputPath` (string, default: `'mergedOutput.json'`) - Path for the output file
- `showStats` (boolean, default: `true`) - Whether to display merge statistics
- `lockBase` (boolean, default: `false`) - When true, top-level keys present in base are never overwritten; overrides may still add new top-level keys

Notes:

- `overrideConfigPaths` accepts a single string or an array of strings.
- Default behavior: `write: true` and output to `mergedOutput.json`.

## Merge semantics

- Plain objects are merged recursively.
- Arrays and non-plain objects (Date, RegExp, etc.) are replaced by the override value.
- Overrides are applied in order; later files take precedence.
- With `lockBase` / `--lock-base`: top-level keys that exist in the base file keep their base values entirely (no nested patching of those keys). Keys that do not exist in base are still merged from overrides in order.

## Error handling

- Invalid JSON in any input file throws an error identifying the file.
- CLI reports missing files and exits with code 2.

## Example

`base.json`

```json
{
	"app": { "port": 3000, "name": "app" },
	"features": ["a", "b"]
}
```

`override.json`

```json
{
	"app": { "port": 8080 },
	"features": ["c"]
}
```

Result (`mergedOutput.json`)

```json
{
	"app": { "port": 8080, "name": "app" },
	"features": ["c"]
}
```

## Matcher

`src/matcher.js` is a separate utility (not part of the JSON merge flow). It looks up names from a list and writes the matching full lines from a base catalog.

### Behavior

1. Reads `text/base.txt` — catalog lines shaped like `NAME:rest-of-line...`
2. Builds a map keyed by the text before the first `:`
3. Reads `text/error.txt` — one name per line to look up
4. For each name that exists in the map, keeps the full matching base line
5. Writes matches to `MATCHED.txt` in the project root and prints how many were found

Unmatched names are skipped. Paths are fixed relative to the working directory, so run it from the project root.

### Usage

```bash
npm run matcher
# or
node src/matcher.js
```

On Windows you can also use `matcher.bat`.

### Input / output

| File | Role |
| --- | --- |
| `text/base.txt` | Source catalog (`key:value...` per line) |
| `text/error.txt` | Names to match (one per line) |
| `MATCHED.txt` | Output — full base lines for names that matched |

### Example

`text/base.txt`

```text
ALPHA_ITEM:token_a:hash_a
BETA_ITEM:token_b:hash_b
GAMMA_ITEM:token_c:hash_c
```

`text/error.txt` (names you want to look up)

```text
BETA_ITEM
MISSING_ITEM
GAMMA_ITEM
```

After `npm run matcher`, `MATCHED.txt` contains only the full base lines whose name matched:

```text
BETA_ITEM:token_b:hash_b
GAMMA_ITEM:token_c:hash_c
```

Console output:

```text
Done. 2 match(es) written to MATCHED.txt.
```

`MISSING_ITEM` is ignored because it is not in `text/base.txt`. The matcher compares only the name before the first `:`, then writes the **entire** matching line from `base.txt`.

## Notes

- The CLI always writes to `mergedOutput.json`. To change output path use the `options.outputPath` parameter when calling `mergeConfigs` programmatically.
- Provide paths absolute or relative to the working directory.
- Matcher inputs/outputs are fixed paths (`text/base.txt`, `text/error.txt`, `MATCHED.txt`); they are not configurable via CLI flags.
