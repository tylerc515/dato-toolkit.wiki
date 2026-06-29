# Tracksheet Generator

The Tracksheet Generator imports TRACE export CSV files and produces
a formatted Excel tracksheet matching the BSI standard template.

## Step 1 - Import Files

Drag and drop your TRACE export CSV files onto the import area, or
click to browse. You can import multiple files at once.

Each CSV file represents one boiler section. The app detects the section
name, customer, location, equipment, and date automatically from the file.

Supported files: `.csv` exports from the TRACE system only.

If a saved project exists for the same customer and equipment, the app
will offer to load it automatically.

## Step 2 - Arrange Sections

Drag section cards to set the order they appear in the tracksheet.
The live preview updates as you reorder.

**Title** - Auto-generated from customer, location, equipment, and year.
Editable directly.

**Additional Sections** - Expand this panel to add:
- Auxiliary Scope Items: additional inspection tasks outside standard
  tube sections (e.g. PT of composite ports, RT of economizer)
- Punchlist: carry-over action items from previous inspections

Click **+ Add Item** to add entries. Each item has a description
and optional notes field.

## Step 3 - Generate Tracker

Choose your output folder and filename, then click **Generate Tracker**.

Options:
- Output folder - defaults to your Desktop
- Filename - pre-filled from the project title
- Also export PDF - generates a PDF alongside the Excel file

After generation, click **Open File** to open the tracksheet in Excel.

## Tracksheet Format

The generated tracksheet includes:
- Customer, location, equipment, and date in the header
- Color-coded legend (Started = yellow, Complete = green)
- BSI logo in the top-left
- All boiler sections with elevation rows
- Status columns: Received, Verifications Run, Verifications Received,
  Final Printed, Wear Printed, Forecasting Printed, Trending Printed,
  Exec Updated, Notes
- Auxiliary scope items and punchlist at the bottom (if added)

## Saving and Reloading Projects

Projects save automatically as you work. To reload:
1. Import the same CSV files
2. The app detects the matching saved project and offers to load it
3. Click Yes to restore your section order, title, and additional items
