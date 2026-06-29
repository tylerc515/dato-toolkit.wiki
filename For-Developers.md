# For Developers

## Repository

https://github.com/tylerc515/dato-toolkit

## Stack

- Python 3.11+
- PyQt6 - GUI framework
- openpyxl - Excel generation
- python-docx - Word document generation
- PyInstaller - portable .exe packaging
- requests - GitHub Releases API
- pandas - CSV parsing

## Project Structure

```
dato-toolkit/
├── main.py
├── app/
│   ├── __init__.py        # Version string - only place to set version
│   ├── window.py          # Main window, frameless, custom title bar
│   ├── splash.py          # Launch splash screen
│   ├── logo.py            # SVG logo rendering via QSvgRenderer
│   ├── parser.py          # TRACE CSV parsing (dynamic row detection)
│   ├── builder.py         # Excel tracksheet generation
│   ├── updater.py         # Update checker and downloader
│   ├── project.py         # Project config save/load
│   ├── history.py         # Export history log
│   ├── styles.py          # QSS stylesheet
│   └── pages/             # One file per app page
├── scripts/
│   ├── generate_icon.py   # Icon generation via PyQt6 (no Cairo needed)
│   └── generate_email_py.py  # Word email generation via python-docx
├── assets/
│   ├── logo.svg           # TC mark (wide aspect ratio)
│   └── icon.ico           # App icon
├── reference_template.xlsx   # Excel format reference (bundled in exe)
├── bsi_logo.jpg              # BSI logo for tracksheet header
└── build.bat                 # PyInstaller build script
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

## Design Tokens

| Token | Value |
|---|---|
| Background | #1a1a2e |
| Surface | #16213e |
| Accent blue | #2f80ed |
| Accent red-pink | #e94560 |
| Success green | #00B050 |
| Text | #eaeaea |
| Font | Segoe UI |
