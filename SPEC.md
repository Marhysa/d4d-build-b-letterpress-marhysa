# Build B specification: Letterpress

Write this so someone who has never seen your Figma file could build the Display from it.

## Overview

The Display is a letterpress-style composition of wood-grain lines, lavender dots, 32° diagonal lines, outlined ampersands, all driven by live weather. Wind thickens and ripples the lines, gusts add more diagonals, humidity fills in the dots, and temperature makes the ampersands heavier. Over a day, visitors watch the ampersands get bolder as it warms, the dots thicken when it's muggy, and the lines crowd together when the wind picks up.

[Figma project file](https://www.figma.com/design/eTaCRdmZfUY8fGvqxTvN7f/d4d-build-b-marhysa?node-id=0-1&t=NWpV8aSmHUH7yKxG-1)

## Inputs

All weather comes from the Open-Meteo forecast API for Madison, requested every 15 minutes. Unites are set in the request, since Open-Meteo return metric by default.

| Input | Open-Meteo variable | Unit | Range you design for | How often it updates |
|---|---|---|---|---|
| Wind Speed | `wind_speed_10m` | mph (`wind_speed_unit=mph`) | 0.6 to 16.3 | Every 15 minutes |
| Relative humidity | `relative-humidity-2m` | % (`relative_humidity_unit=percentage`) | 24 to 92 | Every 15 minutes |
| Wind Gust | `wind_gusts_10m` | mph (`wind_gust_unit=mph`) | 1.3 to 30 | Every 15 minutes |
| Temperature | `temperature_2m` | ºF (`temperature_unit=fahrenheit`) | 43.4 to 83.5 | Every 15 mintues |
| Time of day | Device |   | Midnight to midnight | Continous |

Weather data comes from Open-Meteo. Credit line: "Weather data by Open-Meteo.com", linked to https://open-meteo.com/, shown on `--color-display-credit`.

## Mapping table

One row per behavior. Every row needs a numeric range in and a numeric range out.

| Input | Range in | What changes | Range out | Over a whole day |
|---|---|---|---|---|
| Wind speed | 0.6 to 16.3 mph | Thickness of the wood-grain lines | 3 px at 0.6 mph to 6 px at 16.3 mph. Linear, about 0.19 px per mph (3, 3.75, 4.5, 5.25, 6 px) | Lines thicken as the wind picks up and thin as it calms. |
| Hero effect: type drawers (wind speed) | 0.6 to 16.3 mph | Ripple and hardness of the type-drawer lines only, so each drawer's texture reads differently | Clearly rippled and soft at 0.6 mph to clearly rippled and hard at 16.3 mph. Gets stronger as wind speed rises | Returns to soft when the wind dies down. |
| Relative humidity | 24 to 92% | Density of the lavender dot field | About 1,500 fine dots at 24% to about 30,500 dots at 92%. Fine dots rise linearly; larger, darker dots ease in and build fastest at high humidity | The field fills in as the air gets muggier and thins as it dries. |
| Wind gust | 1.3 to 30 mph | Number of diagonal lines at 32° | 6 lines at 1.3 mph to 23 lines at 30 mph. Linear, about 6 more lines per 10 mph; gap between lines shrinks from about 317 px to 83 px | Lines crowd together in strong gusts and spread out when it's still. |
| Temperature | 43.4 to 83.5 ºF | Outline weight of the ampersands | 1.26 px at 43.4 ºF to 4 px at 83.5 ºF. Linear, about 0.07 px per ºF (1.26, 1.94, 2.63, 3.32, 4 px) | Ampersands get bolder as the day warms and lighter as it cools. |
| Touchscreen: weather override | Same ranges as the feed | Replaces the live values above | Same as each row | Returns to live weather after 2 minutes idle |

Hero effect: a textured type drawer stroke.

## Tokens

Write the resolved value. In Figma, `display/drawer` points `furniture/800`, so `app.css` gets the hex that steps holds.

| Figma variable | CSS token in app.css | Value |
|---|---|---|
| display/paper | `--color-display-paper` | #ECD9D3 |
| display/drawers | `--color-display-drawers` | #614036 |
| display/pantone | `--color-display-pantone` | #CAB7D5, opacity 43% to 84% |
| display/leading | `--color-display-leading` | #D4D0CD |
| display/type | `--color-display-type` | #7C352A |
| display/caption | `--color-display-caption` | #F7F2ED |
| display/credit | `--color-display-credit` | #EFE5DB |

## Touchscreen

| Screen | Control | Mapping row it drives |
|---|---|---|
| Weather override | Wind speed, slider 0.6 to 16.3 mph  | Wind speed rows |
| Weather override | Relative humidity slide, 24 to 92% | Relative humidity row |
| Weather override | Wind gust slide, 1.3 to 30 mph | Wind gust row |
| Weather override | Temperature, 43.4 to 83.5 ºF | Temperature row |
| Day scrub | Timeline, might to now | Day scrub row |

Reference frames and screen exports are in `design/`.

- `calm.png` : wind speed 0.6 mph, no humidity, wind gust 1.3mph, 63.5 ºF
- `medium.png` : wind speed 0.6 mph, no humidity, wind gust 8.5mph, 63.5 ºF
- `extreme.png` : wind speed 8.5mph, 24% humidity, wind gust 8.5 mph, 83.5 ºF

