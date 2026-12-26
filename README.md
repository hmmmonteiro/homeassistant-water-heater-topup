# Water heater shower top-up

A Home Assistant automation blueprint for water heaters that run on a schedule.
If hot water is used outside the schedule, it tops the tank up to a minimum
number of showers, then hands control back to the heater's own program.

Built for an Ariston Velis Tech Dry 80 L using the
[Ariston NET integration](https://github.com/fustom/ariston-remotethermo-home-assistant-v3).
It may suit other heaters that have Manual and Program modes and a sensor for
available showers.

## What it does

- **Tops up:** when the shower count drops below your minimum during a daily
  window, it switches to Manual until enough showers are ready, then back to
  Program.
- **Restores Program after Boost:** useful on heaters that end Boost in Manual.
- **Runs two daily safety checks:** a forgotten Manual goes back to Program
  before your scheduled showers.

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
| Power switch | none | Nothing is sent while the heater is off |
| Eco switch | none | No top-up starts while Eco is on |
| Hold switch | none | A toggle helper that pauses the automation |
| Minimum showers | 1 | Heating starts below this |
| Heat until | 1 | Heating stops at this count |
| Maximum heating time | 90 min | Returns to Program after this |
| Top-ups allowed | 09:00–14:30 | No new top-up starts outside this window |
| Also check when the window opens | off | Turn on for a guaranteed minimum |
| Safety checks | 03:30 and 16:00 | Keep these outside the top-up window |
| Mode names | `MANUAL`, `PROGRAM`, `BOOST` | Must match `operation_list` exactly |

To create a hold switch, go to Settings → Devices & services → Helpers and add
a **Toggle**. Turning it off returns the heater from Manual to Program.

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

