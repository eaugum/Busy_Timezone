# Alfred Timezone

An [Alfred](https://www.alfredapp.com/) workflow: world clock, city lookup, and time conversion across your saved locations.

**Maintainer:** [eaugum](https://github.com/eaugum)  
**Upstream:** Based on [TimeZones-Alfred](https://github.com/jaroslawhartman/TimeZones-Alfred) by Carl Smith ([@CarlosNZ](https://github.com/CarlosNZ)) and Jarek Hartman.

## Changes in this fork

- Bundle ID: `com.github.eaugum.alfred_timezone`
- Auto-update (OneUpdater) removed — no external update checks
- Repository and metadata point to this GitHub project

## Requirements

- macOS  
- [Alfred](https://www.alfredapp.com/) with Powerpack (for workflows)

## Installation

### Option A — Zip as `.alfredworkflow` (recommended)

From the repository root:

```bash
zip -r Busy_Timezone.alfredworkflow . \
  -x ".git/*" \
  -x "*.alfredworkflow" \
  -x ".DS_Store" \
  -x "README.md" \
  -x ".gitignore"
```

Double-click `Busy_Timezone.alfredworkflow` to import into Alfred.

### Option B — GitHub Releases

If a pre-built `.alfredworkflow` is attached to a [Release](https://github.com/eaugum/Busy_Timezone/releases), download and double-click it.

## Usage

| Input | Action |
|--------|--------|
| `tt` | Open the timezone list (type to filter cities or do one-off lookups) |
| `timezone add …` | Add a city using the bundled city database |
| `timezone edit` | Open `timezones.txt` for editing |
| `timezone move` | Relocate the saved cities file (e.g. for sync) |
| `timezone 12h` / `timezone 24h` / `timezone both` | Time display format |
| `timezone date on` / `timezone date off` | Include or omit date in clipboard output |
| `timezone sort on` / `timezone sort off` | Sort favourites vs file order |

In the main `tt` list, **⌥↩** can remove a locale and **⌘↩** toggle favourite (see Alfred workflow notes for exact modifiers).

More behaviour and conversion syntax are described in the workflow’s **About** sheet in Alfred (readme embedded in the workflow).

## Building / developing

Edit scripts and `info.plist` in place, then re-zip as above. The workflow folder must keep `info.plist` at the root of the archive.

## Credits & data

- **GeoIP / city data:** MaxMind GeoLite2-style city locations CSV — see [MaxMind GeoIP](https://dev.maxmind.com/geoip) for licensing and attribution requirements if you redistribute the database.
- **Flag images:** Original workflow credits [free-country-flags.com](http://www.free-country-flags.com) (CC BY-SA 3.0).

## License

No `LICENSE` file is bundled here; respect the terms of upstream projects and third-party data (MaxMind, flag assets) when you distribute this workflow.

## Issues

[github.com/eaugum/Busy_Timezone/issues](https://github.com/eaugum/Busy_Timezone/issues)
