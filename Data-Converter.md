# Data Converter

The Data Converter transforms lab inspection export files into the
Standard Format CSV that TRACE accepts for data import. It supports
three source formats, each on its own tab: **ATS Files**, **TEAM
Files**, and **TDS Files**. One Standard Format CSV is produced per
imported file.

Keyboard shortcut: Ctrl+T opens this page.

## ATS Files

Drop one or more ATS `.xlsx` files onto the import area, or click to
browse. You can import several files at once. The converter reads all
inspection data, metadata, and comment codes automatically from each file.

### Comment code review

Each ATS file carries its own comment code legend (the codes used to mark
things like scaffold interference or restricted access). If a code
can't be automatically matched to a Standard Format symbol, a **Comment
Code Review** section appears above the Output panel listing every code
that needs attention:

- **Auto-mapped** - matched with high confidence, no action needed
- **Suggested match** - matched by description similarity; confirm or
  change it before converting
- **Needs mapping** - no match found; pick a Standard Format code or
  check **Leave as-is** to pass the code through unchanged

Each row has a searchable Standard Symbol picker: type to filter the
list of Standard Format symbols and their descriptions, or click to
browse the full list. Once you confirm a mapping, the app remembers it
for the rest of your session, so you won't be asked to re-map the same
code twice.

The **Convert All** button stays disabled until every comment code needing
review has been confirmed.

### Overwrite confirmation

If any output file already exists in the output folder, a single
dialog lists every conflicting filename and asks whether to overwrite.
Choose **Overwrite** to proceed or **Cancel** to go back and change the
output folder first.

### Output folder

The output folder defaults to the folder of the first file you import.
Use **Browse** to choose a different folder. Your last-used output
folder is remembered and pre-filled the next time you open the Data
Converter.

## TEAM Files

TEAM files are imported as a **batch**: one batch = one inspection on
one piece of equipment. Every file you drop into the TEAM tab shares
the same company, mill, boiler, and inspection date.

### Inspection Details (shared batch metadata)

Once you import at least one file, an **Inspection Details** card
appears. Fill this in once for the whole batch:

- Company Name
- Mill Location
- Boiler Name
- Inspection Date - a Month dropdown and a Year dropdown (the current
  year plus the surrounding ten years)
- NDE Laboratory - pre-filled with "TEAM"

### Section names

Each imported file gets its own editable **Section name**, defaulted
from the filename (underscores become spaces). This becomes the
boiler section on the output header and the output filename
(`{section}_Standard_Format.csv`). It must not be empty for any file.

### Include unmeasured elevations

A batch-wide **Include unmeasured elevations in output** toggle is
checked by default. TEAM exports include every possible elevation
position on the equipment whether it was actually measured this
inspection or not. With the toggle checked, every position is written
to the output; uncheck it to include only elevations that actually
have readings. Toggling it after import does not require
re-importing; the Elevations stat and the conversion output update
immediately.

### Comment code review

Works the same as ATS, except TEAM files already carry Standard Format
symbols directly (there's no code to translate). A symbol is
auto-mapped if the app recognizes it as a valid Standard Format
symbol; anything else needs mapping. There is no description-based
suggested-match tier for TEAM, since there's no description text to
match against.

## TDS Files

Drop one or more TDS `.csv` files onto the import area, or click to
browse. Each file's format is detected automatically as either
**Old** (pre-5.3) or **New** (5.3+) - you don't need to know which
one you have.

### New format (5.3+)

New-format files carry labeled metadata fields (Company Name, Mill
Location, Boiler Name, Inspection Date, Boiler Section, NDE
Laboratory), so all six fields are read directly from the file and
pre-filled on that file's card. A blue "New" badge marks the file.

### Old format (pre-5.3)

Old-format files carry no field labels at all. Company, mill, boiler,
date, and section are inferred from fixed cell positions, and the card
is marked with an orange "Old" badge and a **"Please verify -
auto-detected from position"** note, since positional inference is
less certain than reading a labeled field.

Old-format files never contain an NDE Laboratory value, so that field
is left blank and marked required - you must type it in before
converting. The Convert button stays disabled until every file's
metadata (including NDE Laboratory for Old-format files) is filled in.

Every TDS field on every file's card is editable, whether it was read
directly (New) or inferred by position (Old), so you can correct any
value before converting.

### Include unmeasured elevations

TDS has the same **Include unmeasured elevations in output** toggle as
TEAM, but it defaults **unchecked** - the opposite of TEAM's default.
By default only elevations with actual readings are written; check the
box to also include elevation positions that weren't measured this
inspection.

### Comment code review

Same behavior as TEAM: TDS files already carry Standard Format symbols
directly, so recognized symbols auto-map and anything else needs
review. Comment code symbols are collected across every imported file at once.

## Common behaviors across all three tabs

**Comment code review screen** - appears whenever at least one imported
comment code or symbol isn't already resolved. If every comment code is
auto-mapped, no review screen appears and you can convert immediately.

**Overwrite confirmation** - before converting, the app checks the
output folder for filename conflicts with every file in the current
batch. If any exist, one dialog lists all of them and asks you to
confirm before overwriting.

**File open in another program** - if an output file can't be written
because it's open elsewhere (for example, open in Excel), the result
list shows a friendly message telling you to close the file and
convert again, instead of a raw error.

**Output folder persistence** - the last output folder you chose is
remembered and pre-filled the next time you open the Data Converter,
on any of the three tabs.
