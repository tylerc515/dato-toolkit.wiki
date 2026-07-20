# For Developers

## Repository

https://github.com/tylerc515/dato-toolkit

## Stack

- Python 3.11+
- PyQt6 - GUI framework
- qtawesome - Phosphor icon set used throughout the sidebar and buttons
- openpyxl - Excel generation
- python-docx - Word document generation
- PyInstaller - portable .exe packaging
- requests - GitHub Releases API
- pandas - CSV parsing
- reportlab / pillow - PDF export support

## Project Structure

```
dato-toolkit/
├── main.py                    # Entry point
├── app/
│   ├── __init__.py            # Version string - only place to set version
│   ├── window.py              # Main window: frameless custom title bar, sidebar, page wiring
│   ├── splash.py              # Launch splash screen
│   ├── logo.py                # App logo loading (assets/tc_software_logo.png)
│   ├── parser.py               # TRACE CSV parsing (dynamic row detection)
│   ├── builder.py              # Excel tracksheet generation
│   ├── batch.py                # Batch folder scan + generation
│   ├── email_export.py         # Update email .docx generation
│   ├── pdf_export.py           # PDF export (LibreOffice headless, with fallback)
│   ├── titlegen.py             # Auto-generated tracker titles from TRACE metadata
│   ├── validation.py           # Post-generation output sanity checks
│   ├── history.py              # Export history log (JSON)
│   ├── project.py              # Project config save/load (JSON)
│   ├── settings.py             # Persisted app settings (QSettings)
│   ├── search.py                # Shared list search/filter helpers
│   ├── styles.py                # QSS stylesheet generated from design/tokens.py
│   ├── constants.py             # TRACE CSV column indices and shared constants
│   ├── logging_config.py        # Rotating file logging
│   ├── updater.py                # GitHub Releases update checker/downloader
│   ├── converters/              # ATS, TEAM, TDS parsers + shared comment_code_mapper.py and standard_format_writer.py
│   │   ├── ats_parser.py         # ATS xlsx inspection file parser
│   │   ├── team_parser.py        # TEAM xlsx inspection file parser
│   │   ├── tds_detector.py       # Detects TDS "New" (5.3+) vs "Old" (pre-5.3) format
│   │   ├── tds_new_parser.py     # TDS New-format CSV parser
│   │   ├── tds_old_parser.py     # TDS Old-format CSV parser
│   │   ├── comment_code_mapper.py  # ATS comment code -> Standard Format code mapping
│   │   └── standard_format_writer.py  # Writes parse results as Standard Format CSV for TRACE import
│   ├── design/
│   │   ├── tokens.py             # Single source of truth: colors, spacing, radius, typography
│   │   └── icons.py              # qtawesome/Phosphor icon helper
│   ├── widgets/
│   │   ├── sidebar.py             # Left nav (replaced the old header nav)
│   │   ├── components.py          # PrimaryButton, Card, StatCard, FixedGridTable, etc.
│   │   ├── comment_code_review_widget.py  # Confirms ATS -> Standard Format code mappings before export
│   │   ├── footer.py              # Persistent footer bar shown on every page
│   │   ├── item_editor.py         # Reusable list editor (scope items, punchlist items)
│   │   ├── tracker_preview.py     # Live Excel-style preview mirroring builder.py
│   │   └── update_dialog.py       # Release notes viewer + background update download
│   └── pages/                     # One file per app page
│       ├── dashboard_page.py       # Landing page: quick stats, recent projects/exports
│       ├── import_page.py          # Step 1: import TRACE export CSVs
│       ├── reorder_page.py         # Step 2: arrange sections, rename, edit title
│       ├── generate_page.py        # Step 3: review summary, choose output options, generate
│       ├── batch_page.py           # Batch generation across a folder of TRACE exports
│       ├── converter_page.py       # Data Converter: ATS/TEAM/TDS import -> Standard Format export
│       ├── email_page.py           # Update Email Generator
│       ├── history_page.py         # Full export history log
│       ├── projects_page.py        # Full list of saved projects
│       └── settings_page.py        # Appearance preferences and keyboard shortcuts reference
├── scripts/
│   ├── generate_icon.py            # App icon generation via PyQt6 (no Cairo needed)
│   ├── generate_discord_icon.py    # Discord webhook avatar generation
│   ├── notify_discord_release.py   # Discord release-notification webhook
│   └── parse_release_notes.py      # Parses GitHub release notes for notifications
├── assets/
│   ├── logo.svg                    # TC mark (wide aspect ratio)
│   ├── icon.ico                    # App icon
│   ├── tc_software_logo.png        # Sidebar wordmark
│   └── discord-icon.png
├── examples/                       # Sample input files for local dev/testing - see below
├── tests/                          # pytest suite, one file per module/widget
├── bsi_logo.jpg                    # BSI logo for tracksheet header
└── build.bat                       # PyInstaller build script
```

## Building from Source

```bash
pip install -r requirements.txt
python main.py        # Run in development
pytest                # Run tests
build.bat             # Build portable .exe
```

## Versioning

Version is defined only in `app/__init__.py`:

```python
__version__ = "2.x.x"
```

Use semantic versioning. Tag every release and attach the .exe to
the GitHub release.

## Releasing

```bash
git tag vX.X.X
git push origin main --tags
gh release create vX.X.X dist/DATOToolkit_vX.X.X.exe \
  --title "vX.X.X" \
  --notes "## What's New
- Change one
- Change two"
```

## Design Token System

All colors, spacing, corner radii, and font sizes come from a single
module: `app/design/tokens.py`. No literal hex color, pixel spacing
value, or font size should appear anywhere else in the codebase -
every widget and stylesheet references `Color`, `Spacing`, `Radius`,
or `FontSize` from that file instead. This is what keeps the whole
app visually consistent and makes a future palette change a one-file
edit instead of a grep-and-replace across dozens of widgets.

Icons work the same way: `app/design/icons.py` wraps qtawesome's
Phosphor (`ph.`) icon set behind a single `icon(name, color, size)`
helper, so icon color also always traces back to a token.

### Color

| Token | Value | Use |
|---|---|---|
| `PAGE_BG` | `#0c0c0e` | Page background |
| `SIDEBAR_BG` | `#131316` | Sidebar background |
| `CARD_BG` | `#151517` | Card surfaces |
| `TABLE_HEADER_BG` | `#1a1a1d` | Table header row background |
| `INPUT_BG` | `#0f0f11` | Text input background |
| `BORDER` | `#232326` | Default border |
| `BORDER_STRONG` | `#2f2f34` | Emphasized border |
| `TEXT_PRIMARY` | `#f4f4f5` | Primary text |
| `TEXT_SECONDARY` | `#d4d4d8` | Secondary text |
| `TEXT_MUTED` | `#8b8b90` | Muted labels |
| `TEXT_FAINT` | `#6b6b70` | Faintest text (section labels) |
| `ACCENT` | `#2563eb` | Brand accent (blue - replaced the old red-pink accent) |
| `ACCENT_HOVER` | `#1d4ed8` | Accent hover state |
| `ACCENT_TEXT` | `#7fb0ff` | Accent-colored text (active nav item, links) |
| `ACCENT_BG_TINT` | `#1a2c50` | Active nav item background tint |
| `SUCCESS` | `#00B050` | Success semantic |
| `SUCCESS_HOVER` | `#009a45` | Success hover state |
| `WARNING` | `#f4b13b` | Warning semantic |
| `DANGER` | `#ef4444` | Danger semantic |

### Spacing

| Token | Value (px) |
|---|---|
| `XS` | 4 |
| `SM` | 8 |
| `MD` | 12 |
| `LG` | 18 |
| `XL` | 22 |
| `XXL` | 28 |
| `XXXL` | 36 |

### Radius

| Token | Value (px) |
|---|---|
| `INPUT` | 7 |
| `BUTTON` | 8 |
| `CARD` | 10 |
| `SIDEBAR_ITEM` | 8 |
| `PILL` | 999 |

### Font size

| Token | Value (px) |
|---|---|
| `LABEL` | 15 |
| `SMALL` | 15 |
| `BODY` | 16 |
| `SECTION` | 16 |
| `PAGE_TITLE` | 24 |
| `STAT_NUMBER` | 30 |

Font family is `Segoe UI` (`app.design.tokens.FONT_FAMILY`).

The app ships one theme only (this dark, TRACE-inspired palette).
There is no light-mode QSS.

## Tables: use FixedGridTable

Any tabular UI in the app must be built with `FixedGridTable` in
`app/widgets/components.py`, not a hand-rolled stack of rows.

Before this pattern existed, table rows were each their own
`QHBoxLayout` stacked in a `QVBoxLayout`, with the header row built
as a separate layout on top. Because each row computed its own column
widths independently, header and data columns could silently drift
out of alignment whenever cell content varied in length - a real bug
class that showed up repeatedly on the converter page.

`FixedGridTable` fixes this by driving the header row and every data
row from one shared `QGridLayout`. Columns are declared once as a
list of `{"label": str, "width": int}` (fixed width) or exactly one
`{"label": str, "stretch": True}` (the single column allowed to grow),
and every row added afterward is placed into that same grid - so
column alignment is structurally guaranteed rather than something
each row has to get right on its own. Use `add_row()` to append a row
of widgets and `clear_rows()` to reset without disturbing the header.

## Example Files

The `examples/` folder holds sample input files used during local
development and testing:

```
examples/
├── ats/              # ATS xlsx samples (committed - reference fixtures)
├── team/              # TEAM xlsx samples (gitignored - see below)
├── tds/
│   ├── New/            # TDS 5.3+ format CSV samples (gitignored)
│   └── Old/             # TDS pre-5.3 format CSV samples (gitignored)
├── standard-format/   # Standard Format CSV samples (committed)
└── templates/          # Reference template + sample docs (committed)
```

Real client inspection data (the xlsx files under `examples/team/`
and the CSV files under `examples/tds/`) is intentionally gitignored
and never committed to the repo, per the project's data-handling
policy - only `.gitkeep` placeholders live in those directories in
version control. If you need those files locally for converter
development, get them separately; don't add or force-add them to git.
