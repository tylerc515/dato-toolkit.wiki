# DATO Toolkit

DATO Toolkit is a suite of desktop tools for NDE inspection teams at
Boiler Services and Inspection LLC. It parses TRACE system export files
and generates formatted Excel tracksheets and Word update emails for
outage inspections, and converts ATS, TEAM, and TDS export files into a
standard CSV format.

Built and maintained by [Tyler Chambers](https://github.com/tylerc515).

## Latest Release: v2.6.0

- Every dialog now has a visible border and rounded corners. Confirmation
  and error messages use the in-app dialog style instead of the plain
  Windows message box.
- Long tooltips wrap to a readable width instead of running off the edge
  of the window.
- Cards no longer draw a stray border around every label inside them
  (drop zones while dragging, success cards, the update banner).
- Icon-only buttons (help, remove, edit, history actions) rendered blank
  and now show their icons.
- Dashboard recent lists and Step 3 scroll at small window heights
  instead of clipping text and buttons.
- The footer bar has a link to the BSI website.

See the [full release notes](https://github.com/tylerc515/dato-toolkit/releases/tag/v2.6.0).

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
