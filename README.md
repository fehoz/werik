# facum

facum, the kemocuj release, is a row 1: fix - numeric-looking IDs lose leading zeros when opened, written in spread.

Sci notation checks for CSV files (python, single file, no dependencies)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Install

```sh
pip install git+https://github.com/fehoz/werik
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m facum input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: numeric-looking IDs lose leading zeros when opened in spreadsheets, and Excel adds a BOM and may use semicolons in some locales.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Empty trailing columns change the field count per row.
- Header names often differ only in case, spaces or punctuation.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
facum: row 1: fix - numeric-looking IDs lose leading zeros when opened in spread
facum: row 2: fix - Excel adds a BOM and may use semicolons in some locales
facum: row 3: fix - mixed line endings appear when files are concatenated
facum: row 4: fix - empty trailing columns change the field count per row
facum: row 5: warn - header names often differ only in case, spaces or punctuatio
facum: row 6: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
facum: row 7: ok - numeric-looking IDs lose leading zeros when opened in spread
facum: row 8: warn - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
