# Update Email Generator

The Update Email Generator creates a formatted Word document (.docx)
using the standard BSI NDE status update email structure.

## Accessing the Generator

- From the dashboard: click **Generate Update Email**
- After generating a tracksheet: click **Generate Update Email**
  on the success card
- From the left sidebar: click **Update email**

## Linking a Tracker Project

If you have already generated a tracksheet for this project, the email
generator links to it automatically and pre-fills scope of work sections,
other scope items, and punchlist items.

If no project is linked, click **Load Project File** to browse for a
saved project (.json), or **Browse Recent Projects** to pick from
your recent history.

## Filling in the Email

**Project Info**
- Boiler name (auto-filled from linked project)
- Status date and time (defaults to today)

**Overall Status**
- Total initial data percentage (0-100)
- Summary text (auto-filled based on percentage, fully editable)

**Discovery Based on Scope Work**
- Add bullet items for findings from tube work
- Leave empty for "None reported at this time."

**Discovery Based on Visual Inspection**
- Same structure as scope work findings

**Scope of Work**
- One line per section, pre-filled from the linked project
- Status options per section:
  - No initial data received (default)
  - In progress
  - 100% of initial data received. Verifications complete. No issues noted.
  - Custom (free text)

**Other Scope Items**
- Pre-filled from Auxiliary Scope Items in the linked project
- Set a status line for each item

**Punchlist**
- Pre-filled from punchlist items in the linked project

## Generating the Document

Set your output filename and folder, then click **Generate Email Document**.
The output is a `.docx` file ready to open in Word and send.

## Email Format

- Opening paragraph with inspection date and time
- Color-coded legend (Complete = green, In Progress = yellow,
  Issues Noted = red)
- Boiler name heading (bold)
- Overall status summary
- Discovery sections
- Scope of work with per-section status lines
- Other scope items (purple heading)
- Punchlist (purple heading)
