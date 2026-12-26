# Water heater shower top-up

A Home Assistant automation blueprint for water heaters that run on a schedule.
If hot water is used outside the schedule, it tops the tank up to a minimum
number of showers, then hands control back to the heater's own program.

Built for the Ariston Velis Tech Dry 50, 80 and 100 L, using the
[Ariston NET integration](https://github.com/fustom/ariston-remotethermo-home-assistant-v3).
It may suit other heaters that have Manual and Program modes and a sensor for
available showers.

## What it does

- **Tops up:** when the shower count drops below your minimum during a daily
  window, it switches to Manual until enough showers are ready, then back to
  Program.
- **Restores Program after Boost:** useful on heaters that end Boost in Manual.
- **Keeps the heater in Program:** every 10 minutes, Manual is switched back to
  Program, except during a top-up or while the hold switch is on.

It doesn't use Boost for top-ups, because on the heater it was built for, Boost
always heats to 80 °C.

## Requirements

- Home Assistant 2024.10 or newer
- A `water_heater` entity with Manual and Program modes
- A sensor that reports the number of available showers

## Installation

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhmmmonteiro%2Fhomeassistant-water-heater-topup%2Fblob%2Fmain%2Fwater_heater_topup.yaml)

Select the button above, or install it manually:

1. Copy `water_heater_topup.yaml` to
   `/config/blueprints/automation/water_heater_topup/`.
2. In Developer Tools → YAML, reload automations.
3. In Settings → Automations & scenes → Blueprints, select
   **Water heater shower top-up**.

## Settings

| Setting | Default | Notes |
|---|---|---|
| Heater model | Other | Choose 50, 80 or 100 L to apply the limits below |
| Power switch | none | Nothing is sent while the heater is off |
| Eco switch | none | No top-up starts while Eco is on |
| Hold switch | none | A toggle helper that pauses the automation, so you can stay in Manual |
| Minimum showers | 1 | 1 to 4. Heating starts below this |
| Heat until | 1 | 1 to 4. Heating stops at this count |
| Maximum heating time | 90 min | 60 to 240 min. Returns to Program after this |
| Top-ups allowed | 09:00–14:30 | No new top-up starts outside this window |
| Also check when the window opens | off | Turn on for a guaranteed minimum |
| Mode names | `MANUAL`, `PROGRAM`, `BOOST` | Must match `operation_list` exactly |

To create a hold switch, go to Settings → Devices & services → Helpers and add
a **Toggle**. Turning it off returns the heater from Manual to Program.

### Limits for each model

Home Assistant sliders can't change their range by model, so the blueprint
enforces the limits instead. Anything above your model's limit is lowered
automatically.

| | 50 L | 80 L | 100 L |
|---|---|---|---|
| Highest **Minimum showers** and **Heat until** | 2 | 3 | 4 |
| Highest **Maximum heating time** | 105 min | 150 min | 210 min |
| Rated full heating time (ΔT 45 °C) | 1 h 34 min | 2 h 16 min | 2 h 47 min |
| Rated time to the first shower | 46 min | 46 min | 46 min |
| Rated water at 40 °C (V40)* | 80 L | 125 L | 156 L |

The shower limits are V40 divided by 40 L per shower. The 100 L works out at 3.9,
so 4 showers may need a target temperature above 65 °C. The time limits are the
heating times plus a margin. **Other** applies no limits.

If a value is still more than your heater can reach, for example because the
target temperature is low, top-ups run to the time limit or never start.

\* Published for the related Velis Dune and Velis Pro Dry models, as no V40
figure was found for the Velis Tech Dry itself.

## Good to know

- Manual uses the heater's own target temperature. If that is too low, the
  shower count may never be reached and the top-up runs to its time limit.
- Changes made on the heater's panel are only seen when the integration next
  polls, so reactions can lag by a few minutes.
- If you select Manual on the panel during a top-up, it still returns to Program
  when the top-up ends. Use the hold switch to stay in Manual.
- Turning Eco on during a top-up doesn't stop that top-up.
- The heater's thermostat and safety devices stay in charge of the heating.

## Testing

WIP.

