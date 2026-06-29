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

## Contact

GitHub: [tylerc515](https://github.com/tylerc515)
