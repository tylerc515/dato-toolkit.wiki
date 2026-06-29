# Project Files

DATO Toolkit saves project configurations so you can reload and
regenerate tracksheets without re-importing your CSV files.

## Where Projects Are Saved

```
%APPDATA%\DATOToolkit\projects\
```

On most Windows machines:

```
C:\Users\{YourName}\AppData\Roaming\DATOToolkit\projects\
```

Each project is a `.json` file named after the project title.

## What Is Saved

- Project title
- Customer, location, equipment, and date
- Section order and display names
- File paths to the original CSV files
- Auxiliary scope items and punchlist items
- Last used output folder and filename
- PDF export preference

## Reloading a Project

When you import CSV files matching a saved project (same customer,
location, equipment, and date), the app offers to load it automatically.
You can also load manually from the Update Email Generator using
**Load Project File**.

## If CSV Files Have Moved

If the app cannot find the original CSV files, it shows a warning with
a **Re-link** button for each missing file. Click **Re-link** to browse
to the file at its new location.

## Export History

Every generated file is logged at:

```
%APPDATA%\DATOToolkit\history.json
```

View the full history from the dashboard or the History nav item.
