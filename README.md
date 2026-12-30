# csv.mojo

[![Mojo Forge](https://img.shields.io/badge/Mojo_Forge-csv-0ea5e9)](https://prefix.dev/channels/mojo-forge/packages/csv) [![CI](https://github.com/magmalake/csv.mojo/actions/workflows/ci.yml/badge.svg)](https://github.com/magmalake/csv.mojo/actions/workflows/ci.yml)

Part of [**magmalake**](https://magmalake.org) — data lake building blocks in Mojo.

A small, from-scratch **RFC-4180 CSV parser** in Mojo. One UTF-8-safe state
machine over codepoints — no dependencies.

Handles the cases a naive split-on-comma gets wrong:
- `"`-quoted fields with **embedded commas** (`"AMAZON.COM, INC."`)
- quoted numbers with separators (`"1,234.56"`)
- **embedded newlines** inside quoted fields
- **escaped quotes** (`""` → `"`)
- CRLF or LF line endings; blank lines dropped

Unquoted fields are trimmed; quoted fields are kept verbatim. Returns all rows
including the header.

## Use

```mojo
from csv import parse, read

def main() raises:
    var rows = read("statement.csv")     # List[List[String]]
    var rows2 = parse(text)              # parse an in-memory String
    for r in rows:
        ...
```

From a checkout, build with `-I ../csv.mojo/src` (no FFI, no link flags).

## Install

From [Mojo Forge](https://forge.mojolang.org), in a pixi project:

```sh
pixi workspace channel add https://conda.modular.com/max https://forge.mojolang.org
pixi add "mojo==1.3.0" "https://forge.mojolang.org::csv"
```

## API

| function | signature | notes |
|---|---|---|
| `parse` | `parse(text: String) -> List[List[String]]` | parse in-memory CSV text |
| `read` | `read(path: String) -> List[List[String]]` | read a file, then `parse` |

## Test

```sh
pixi run test   # RFC-4180 conformance cases
```

Extracted from [dacular](https://github.com/millfolio/dacular)'s vault readers so
any project can reuse it.
