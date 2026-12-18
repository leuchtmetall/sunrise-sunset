> [!NOTE]
> AI usage disclosure: Most of the code in this project is AI generated.

# A simple sunrise/sunset calendar in a single html file.
[Open with example data](https://leuchtmetall.github.io/sunrise-sunset/)

This project is a calendar for displaying the sunrise and sunset times for multiple locations. It is deliberately contained in a single html file, so it can be used anywhere where html files with JavaScript are supported.

## What it shows:
- Main calendar:
  - Sunrise and sunset times for each configured location.
  - Solstice and Equinox times per location.
  - Moon phases (new, half, and full moon) with time per location.
  - Optional month graph with sunrise/sunset curves, translucent daylight areas, and local/UTC time axes.
- Detailed sun position dialog (single day):
  - sunrise, noon, sunset and day length per location.
  - 24h sun position graph for all locations, with astronomical, nautical, and civil dawn/dusk.
  - optional aligning by solar noon, to compare day length between locations.

## Configuration:
The displayed locations can be configured by editing the `PRESET_LOCATIONS` array near the top of the script. Alternatively the locations can be set via url parameters (This can also be done using the included location editor).
