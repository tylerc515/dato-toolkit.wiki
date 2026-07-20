# Troubleshooting

## "Windows protected your PC" on launch

Click **More info** then **Run anyway**.
See [Installation](Installation) for details.

## "Generation Failed - Permission denied"

The output file is already open in Excel. Close it and try again.
If the issue persists, choose a different output folder in Step 3.

## CSV file shows an error on import

Check that:
- The file is a direct export from the TRACE system
- The file is not corrupted or partially downloaded
- The file extension is .csv

## Sections are missing elevations

Make sure you are using the latest version of DATO Toolkit.
Check [Releases](https://github.com/tylerc515/dato-toolkit/releases).

## Update check fails silently

The update check requires an internet connection. On restricted networks
the check fails silently and the dot stays gray. Check for updates manually
at the [Releases page](https://github.com/tylerc515/dato-toolkit/releases).

## App crashes on launch

Try running as Administrator (right-click the .exe, Run as administrator).
If the issue persists, check the log file:

```
%APPDATA%\DATOToolkit\logs\app.log
```

Send the log contents to Tyler Chambers for support.

## Saved project won't load - CSV files missing

Use the **Re-link** button next to each missing file and browse to
the new location.

## "Files Already Exist" dialog in the Data Converter

This is normal, not an error. It means the output folder already has
a Standard Format CSV with the same name from a previous conversion.
Choose **Overwrite** to replace it and continue, or **Cancel** to go
back and pick a different output folder first. See
[Data Converter](Data-Converter) for details.

## "Needs mapping" status in the Data Converter

This means a comment code or symbol in your imported file could not be
automatically matched to a Standard Format code. Use the searchable
Standard Symbol picker on that row: type to filter the list, or click
to browse it, and pick the matching code. If the code should pass
through unchanged, check **Leave as-is** instead. The Convert button
stays disabled until every row needing review is resolved. See
[Data Converter](Data-Converter) for the full comment code review workflow.

## Data Converter output file open in another program

Same cause as the tracksheet case above: the output CSV is already
open in Excel (or another program). Close it and convert again. This
applies to Standard Format CSV output from any of the three Data
Converter tabs (ATS, TEAM, TDS).

## Contact

GitHub: [tylerc515](https://github.com/tylerc515)
