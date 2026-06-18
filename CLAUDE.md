# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

EuroScope sector file package for the **Magadan FIR (UHMM)** on the VATSIM network. It is pure data — no build system, no tests, no scripts. "Editing" means modifying text configuration files that EuroScope reads at runtime.

The main entry point is `Magadan East.prf`, which references all other files by relative path.

## Key File Types

| Extension | Purpose |
|-----------|---------|
| `.prf` | EuroScope profile — master file listing all plugins, sounds, and settings files |
| `.sct` | Sector file — VORs, NDBs, airports, fixes, airways, geo polygons |
| `.ese` | Enhanced sector file — ATC positions, procedures, free-text labels |
| `.asr` | Active Screen Recording — saved radar screen layout and display settings |
| `.txt` | Settings files (tags, symbology, plugin state, login profiles, etc.) |

## Directory Layout

```
Sector/             Core sector data (.sct, .ese)
ASR/                Radar screen configurations per position/runway
  MSDAPP/           MSD approach screens
Settings/           EuroScope settings loaded by the .prf
NavData/            Navigation data (airways, airports, AIRAC cycle)
ICAO/               ICAO aircraft/airline tables used by EuroScope
Plugins/
  TopSky/           TopSky plugin files and configuration
  Ground Radar Plugin/
  vTools/
  DiscordEuroscope/
Sounds/             EuroScope alert sounds
```

## Covered Airports and ATC Positions

**Primary airports:** UHMM (Sokol/Magadan), UHPP (Yelizovo/Petropavlovsk-Kamchatsky), UHMA (Ugolny/Anadyr), UHMP (Pevek)

**UHMM control sectors** (defined in `Sector/Magadan-East.ese` `[POSITIONS]` section):
- `UHMM_CTR` — Magadan Control 134.600 (full FIR)
- `UHMM_S_CTR` — South sector 135.600
- `UHMM_N_CTR` / `UHMM_N1_CTR` / `UHMM_N2_CTR` — North sectors
- `UHMM_K1_CTR` / `UHMM_K2_CTR` — Kamchatka sectors
- `UHMM_O_CTR` — Oceanic sector

**SSR squawk ranges** (from `Plugins/TopSky/TopSkySSRCodes.txt`):
- UHMM CTR variants: 6535–6577
- UHMM APP/TWR: 6501–6534
- UHPP: 6630–6657
- UHMA APP/TWR: 1620–1627

## Navigation Data

- Current AIRAC cycle: **2310** (`NavData/cycle.txt`)
- Transition altitude: **10 000 ft** (`Settings/General.txt`)
- Transition levels (from `Plugins/TopSky/TopSkyAirspace.txt`):
  - UHMM: TL 110 (QNH ≥ 1012) / TL 120 (QNH < 976)
  - UHPP: TL 100 (QNH ≥ 1012) / TL 110 (QNH < 976)

## Active Plugins

1. **Ground Radar Plugin** — `Plugins/Ground Radar Plugin/GRplugin.dll`
2. **vTools** — `Plugins/vTools/vTools.dll` — QFE calculations, approach radar view
3. **TopSky** — `Plugins/TopSky/TopSky.dll` — coordination, STCA, areas, SSR management
4. **DiscordEuroscope** — `Plugins/DiscordEuroscope/DiscordEuroscope.dll`

**TopSky simulated PSR radar sites** are defined in `Plugins/TopSky/TopSkyRadars.txt`. Each entry has a name, a `POSITIONS` prefix filter (`UH` covers all UHMM/UHPP/UHMA/UHMP callsigns), and a geographic `LOCATION`. The FIR has 19 PSR sites ranging from Sokol and Yelizovo in the south to Tiksi and Chokurdah in the north. Add new sites here when modelling radar coverage changes.

## Common Editing Tasks

**Adding/changing an ATC position:** edit `Sector/Magadan-East.ese` under `[POSITIONS]`. Format: `Callsign:Name:Frequency:ID:Suffix:Airport:Type:-:-:SquawkLow:SquawkHigh:BoundaryCoords...`

**Adding geo data (airways, polygons, geo lines):** edit `Sector/Magadan-East.sct` in the appropriate section (`[GEO]`, `[AIRWAY]`, `[ARTCC]`, `[ARTCC HIGH]`, `[ARTCC LOW]`, etc.). Coordinates use `NDDMM.SS.sss EDDDMM.SS.sss` format.

**Adding/editing restricted or danger areas for TopSky:** edit `Plugins/TopSky/TopSkyAreas.txt`. Each area block needs `AREA`, `CATEGORY`, `LABEL`, `LIMITS`, and `ACTIVE` entries followed by the polygon coordinates.

**Changing SSR squawk allocations:** edit `Plugins/TopSky/TopSkySSRCodes.txt`. Format: `RANGE::low:high` then `UNIT:callsign`.

**Modifying a radar screen layout:** edit the relevant `.asr` file under `ASR/`. The `SECTORFILE` line inside each `.asr` uses an absolute path — if the repo is moved, update that line.

**Plugin settings** (list columns, window positions): `Settings/Plugin.txt`. Changes here are also written back by EuroScope when the session is saved.

**ATIS URL template:** `Settings/General.txt` key `m_VoiceAtisBuilderUrl` (also saved in `Magadan East.prf` under `LastSession/atis_url0`).

## Coordinate Format

EuroScope uses the format `NDDMM.SS.sss` / `EDDDMM.SS.sss` (degrees, minutes, decimal seconds with leading zeros). Always keep six decimal-second digits and trailing zeros. Western/Southern hemispheres use `W`/`S` prefix.

## Missing File

`Settings/alias.txt` is referenced in `Magadan East.prf` (`Settings alias \Settings\alias.txt`) but does not exist in the repo. EuroScope will silently skip it, but if alias commands are needed, create this file — each line is `.ALIAS text to expand`.

## Updating AIRAC Data

`NavData/` files (`airway.txt`, `icao.txt`, `isec.txt`, `ICAO_Airports.txt`) and `NavData/cycle.txt` must be updated together when advancing AIRAC cycles. The `ICAO/` directory holds aircraft and airline tables separately from the NavData cycle files.
