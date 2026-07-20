# DATO Toolkit

DATO Toolkit is a suite of desktop tools for NDE inspection teams at
Boiler Services and Inspection LLC. It parses TRACE system export files
and generates formatted Excel tracksheets and Word update emails for
outage inspections, and converts ATS, TEAM, and TDS export files into a
standard CSV format.

Built and maintained by [Tyler Chambers](https://github.com/tylerc515).

## Latest Release: v2.5.0

- The Data Converter's "Flag Review" is now **Comment Code Review**. The
  `*`, `/`, and similar symbols are comment codes, not flags, so the
  section, column headers, and status labels were renamed to match.
- Data Converter tooltips that still described it as ATS-only now
  correctly reflect ATS, TEAM, and TDS support.
- The Recent Projects picker no longer cuts off long project titles at
  the larger font size. Long titles shorten with an ellipsis and show
  the full name on hover, with no sideways scrollbar.

See the [full release notes](https://github.com/tylerc515/dato-toolkit/releases/tag/v2.5.0).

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
