# DATO Toolkit

DATO Toolkit is a suite of desktop tools for NDE inspection teams at
Boiler Services and Inspection LLC. It parses TRACE system export files
and generates formatted Excel tracksheets and Word update emails for
outage inspections, and converts ATS, TEAM, and TDS export files into a
standard CSV format.

Built and maintained by [Tyler Chambers](https://github.com/tylerc515).

## Latest Release: v2.6.1

- TRACE export CSVs that were never re-saved in Excel failed to import
  with "Expected 7 fields in line 5, saw 8". Files straight out of TRACE
  have rows of different widths; the parser now pads every row to the
  widest one and imports them the same as Excel-saved files. Batch
  generation is fixed by the same change.
- Metadata values with leading whitespace (such as a date exported as
  " October 2026") are trimmed before use.
- The tracksheet parser no longer depends on pandas, so the exe is
  about 14 MB smaller.

See the [full release notes](https://github.com/tylerc515/dato-toolkit/releases/tag/v2.6.1).

## Tools

- **Tracksheet Generator** - Import TRACE export CSV files, arrange
  sections, and generate a formatted Excel tracksheet matching the
  BSI standard template
- **Update Email Generator** - Generate formatted Word document status
  update emails pre-filled from your tracksheet project
- **Data Converter** - Import ATS, TEAM, or TDS export files and convert
  them into a standard format CSV

## Navigation

DATO Toolkit uses a left sidebar for navigation, not a top header bar.
The sidebar has a **Tools** section followed by **Settings** at the
bottom, separated by a divider:

- Dashboard
- Tracksheet
- Update email
- Data converter
- History
- Settings (bottom, separate from the Tools list)

The Tools list also includes an **ASME Calculator** link. It isn't an
in-app page - clicking it opens the ASME tube calculator in your default
web browser instead of switching pages.

## Quick Start

1. Download the latest `DATOToolkit_vX.X.X.exe` from
   [Releases](https://github.com/tylerc515/dato-toolkit/releases)
2. Double-click to run - no installation required
3. Import your TRACE export CSV files
4. Arrange sections and generate your tracksheet

## Pages

- [Installation](Installation)
- [Tracksheet Generator](Tracksheet-Generator)
- [Update Email Generator](Update-Email-Generator)
- [Data Converter](Data-Converter)
- [Project Files](Project-Files)
- [Settings](Settings)
- [Updating the App](Updating-the-App)
- [Troubleshooting](Troubleshooting)
- [For Developers](For-Developers)
