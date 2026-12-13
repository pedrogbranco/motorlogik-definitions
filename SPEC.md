# motorlogik-definition/1

A community definition is one JSON file, named `<ECU>-<software>.mldef.json` (for example `MED9-1037386817.mldef.json`). It holds a card that says which read it was made on and how, and the definition itself as an [xdfkit](https://github.com/nyetlabs/xdfkit) model.

```json
{
  "standard": "motorlogik-definition/1",
  "family": "MED9",
  "read": { "partNumber": "8P0907115K", "hardware": "0261S02341", "software": "1037386817", "size": 2097152, "sha256": "<64 hex digits>" },
  "author": "the name to credit (optional)",
  "made": "How it was made: tools, which files were compared, what was logged, whether an AI helped.",
  "maps": [
    { "name": "MY_MAP", "source": "stock-vs-tuned", "confidence": "medium", "note": "optional" }
  ],
  "definition": { "schema": "xdfkit-model/1", "categories": [ ... ], "objects": [ ... ] }
}
```

| Field | |
|---|---|
| `family` | `ME7`, `EDC15`, `M3.8`, `EDC16` or `MED9`: the Motorlogik app that opens it |
| `read` | Part, hardware and software numbers, size in bytes, and the SHA-256 of the read it was made on. The read itself is never shared. `software` or `partNumber` is required. |
| `made` | Required: how the definition was made, in plain words |
| `maps[].source` | `found-in-file` (found by Motorlogik or another tool in the read), `stock-vs-tuned` (where a tuned file differs from stock), `code-analysis` (followed the ECU's program to the table), `own-logging` (confirmed by logging), `own-definition` (from your own definition file), `other` (say what in `note`) |
| `maps[].confidence` | `high`, `medium` or `low`. Be honest: low is useful too. |
| `definition` | An xdfkit model (`xdfkit-model/1`). Motorlogik shows 8 and 16-bit maps with a plain factor and offset; 16-bit values must say their byte order (`"endian": "little"` or `"big"`). |

## Rules

- Never guess an address, size, byte order or scaling. Describe only what the read shows, and check every map against it.
- No reads, and no DAMOS, A2L or commercial definitions you have no right to share.
- One file per software version. A better version of a file replaces it, with the old maker credited in `made`.

## Making one

`prepare-definition` (command line) and `prepare_definition` (MCP) write this file from plain map descriptions or from a definition you have. They check every map lies inside the read, have xdfkit check the definition, and fill in the card. Plain map descriptions look like this:

```json
[{ "name": "MY_MAP", "title": "What it is", "category": "Boost", "address": "0x1C436E", "rows": 6, "cols": 16,
   "bits": 16, "endian": "big", "signed": false, "factor": 1, "offset": 0, "unit": "raw",
   "x": { "address": "0x1C434E", "bits": 16, "endian": "big", "factor": 1, "offset": 0, "unit": "raw" },
   "y": { "address": "0x1C4342", "bits": 16, "endian": "big", "factor": 1, "offset": 0, "unit": "raw" },
   "source": "found-in-file", "confidence": "low", "note": "Found by Motorlogik MED9." }]
```

`read_map` (MCP) and `map --json` (command line) report how each map and its axes are stored (`storage`), so a found map can be described exactly. `check-definition` / `check_definition` check a file, and with a read, whether it was made on that read.
