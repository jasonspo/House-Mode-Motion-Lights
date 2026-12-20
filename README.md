# 🏠 House Mode Motion Lights

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fjasonspo%2FHouse-Mode-Motion-Lights%2Fblob%2Fmain%2Fhouse_mode_motion_light.yaml)

A Home Assistant blueprint that turns lights on and off with occupancy and makes the lighting follow your **House Mode**. The same game room can be bright white on a *Normal* day, neon and color-cycling in *Arcade* mode, and party-colored in *Party* mode. Switch the mode and every room that's occupied updates right away.

> Forked from **[Motion Light](https://github.com/atilapastor/Motion-light-blueprint-for-home-Assistant)** by **Atila_Pastor**. All the original features are kept, and the original blueprint (`motion_light.yaml`) is still in this repository.

---

## Features

- **House Modes you define and rename:** Normal, Party, Arcade, Movie, Away or anything else. They live in one Dropdown helper that you can rename or extend at any time.
- **Recall your own scenes:** build a scene once in the HA scene editor (every light with its own color, brightness and effect) and pick it for a mode, or for Normal. Nothing is re-created in the blueprint.
- **Scene-aware turn-off:** when the room empties, every light and switch inside this room's scenes is turned off automatically, along with any Room lights. You don't need to list them twice.
- **Up to 6 mode slots per room.** For each mode you choose:
  - **When occupied:** activate a scene, apply custom settings (brightness, color temperature or RGB, light effect such as WLED "Rainbow"), use the Normal settings, run custom actions, turn the lights off, or do nothing
  - **When empty:** turn off (with optional dim-first), switch to a *standby scene* (e.g. just the arcade marquees glowing), or leave the lights on
  - **Its own empty delay**, e.g. 2 minutes in Normal and 30 in Party
  - **Ignore the darkness check**, so Arcade or Party lights come on even in daylight
- **Live mode switching:** changing the House Mode while the room is occupied re-lights it immediately. If the room is empty, the new mode's vacant behavior starts.
- **Mode dropdowns filled from your helper:** each slot's Mode name lists your House Mode options, so you pick instead of typing. Or leave the names blank and the slots follow the helper's option order, so renames never break anything.
- **Several sensors per room:** the room is occupied while *any* sensor is on (e.g. mmWave presence plus PIR motion).
- **Doesn't fight you:** while the room stays occupied, the scene isn't re-applied on every motion event, so your manual tweaks stay. This is optional.
- **Recovers after a restart:** after HA restarts, lights left on in an empty room still turn off.
- **Everything from the original Motion Light:** off timer, sunset/sunrise and lux checks, color temperature or RGB, fade-in, dim before off, night light window, and switches/relays.

## Requirements
- Home Assistant **2024.10** or newer
- An occupancy, presence or motion `binary_sensor` per room
- A **Dropdown helper** (`input_select`) or `select` entity for the House Mode
- Scenes and/or lights and switches. A scenes-only room needs no light list.

---

## Quick start

### 1. Create the House Mode helper (once)
*Settings → Devices & services → Helpers → Create helper → **Dropdown***
- Name: **exactly** `House Mode`, so the entity ID is `input_select.house_mode`. The blueprint's mode-slot dropdowns are filled from this entity.
- Options, for example: `Normal`, `Party`, `Arcade`, `Movie`, `Away`

To rename a mode later, edit the option here.

### 2. Make scenes for the modes that should look different
*Settings → Automations & scenes → Scenes → Add scene*. Add the room's lights, set each light's color, brightness and effect, then save. For example:

| Scene | What it looks like |
|---|---|
| `scene.game_room_arcade` | Ceiling 20% purple, LED strips cycling "Rainbow", cabinet backlights cyan |
| `scene.game_room_arcade_standby` | Everything off except the marquee strip at 10% |
| `scene.game_room_party` | Everything 80%, alternating magenta and blue |

### 3. Create one automation per room
Import the blueprint with the button above, then *Settings → Automations → Create automation → House Mode Motion Lights*.

**Example: game room downstairs**

| Setting | Value |
|---|---|
| Occupancy sensors | `binary_sensor.game_room_presence` |
| Room lights | *(optional, since the scenes' lights are found automatically)* |
| House Mode helper | `input_select.house_mode` |
| Slot 1 (Normal) | Use Normal settings with Normal scene `game_room_normal`, off after 10 min |
| Slot 2 (Party) | Scene `game_room_party`, ignore darkness, empty delay 30 min |
| Slot 3 (Arcade) | Scene `game_room_arcade`, ignore darkness, standby scene `game_room_arcade_standby` after 15 min |
| Slot 4 (Movie) | Turn the lights off |

Each slot's **Mode name** is picked from the dropdown (Normal, Party, Arcade, Movie).

### 4. Test it
Walk into the room, change the House Mode from a dashboard, and watch the lights change. If something doesn't happen, open the automation menu (⋮) and choose **Traces**.

---

## 💡 Ways to choose the House Mode

**Dashboard tile with a mode picker.** Tap a mode right on the card:
```yaml
type: tile
entity: input_select.house_mode
name: House Mode
icon: mdi:home-switch
features:
  - type: select-options
```

**One-tap buttons.** Make one button per mode:
```yaml
type: button
name: Arcade
icon: mdi:gamepad-variant
tap_action:
  action: perform-action
  perform_action: input_select.select_option
  target:
    entity_id: input_select.house_mode
  data:
    option: Arcade
```

**Automatic: arcade cabinets turned on means Arcade mode.** Put the cabinets on a smart plug that measures power:
```yaml
triggers:
  - trigger: numeric_state
    entity_id: sensor.arcade_plug_power
    above: 40
    for: { minutes: 1 }
actions:
  - action: input_select.select_option
    target: { entity_id: input_select.house_mode }
    data: { option: Arcade }
```

**Automatic: back to Normal overnight.** This way a party doesn't last forever:
```yaml
triggers:
  - trigger: time
    at: "03:00:00"
conditions:
  - condition: not
    conditions:
      - condition: state
        entity_id: input_select.house_mode
        state: Normal
actions:
  - action: input_select.select_option
    target: { entity_id: input_select.house_mode }
    data: { option: Normal }
```

**More ideas:**
- **Voice (Assist, Alexa, Google):** make a script per mode (e.g. "Arcade mode" runs `input_select.select_option`) and expose the scripts to your voice assistant. Then say "turn on Arcade mode".
- **NFC tags:** tap your phone on a tag by the game-room door. Use a *Tag scanned* trigger that selects Arcade.
- **Remotes or wall buttons:** a Zigbee or Z-Wave scene controller with one button per mode, or one button that steps through the modes with `input_select.select_next`.
- **Calendar:** a Local Calendar event titled "Party" switches to Party mode at its start time and back to Normal at its end.
- **Away:** when everyone leaves (`zone.home` drops to 0), switch to Away. Give Away the "Do nothing" or "Turn the lights off" behavior.
- **Phone widgets:** use the companion app's Home Screen widget or Apple Shortcuts / Android quick-settings tiles to switch modes.

---

## How slots match modes
- **Pick from the dropdown (recommended):** each slot's Mode name dropdown is filled from `input_select.house_mode`. The slot matches that mode wherever it is in the list (not case sensitive), so reordering is safe. If you rename a mode, pick it again in the slot.
- **Leave Mode name blank:** slot *N* follows the helper's *N*th option. Renames need no change, but reordering the options shifts which slot each mode uses.
- **Different helper entity ID?** The dropdowns are empty, but you can still type the mode name or leave it blank.
- Use one approach or the other within an automation. Modes with no matching slot use the **Normal settings**.

## Variables for custom actions
`current_mode`, `slot_index` (0-based, −1 = no match), `on_action`, `occupied_now`, `lights`, `switches`

## Credits & disclaimer
Original Motion Light blueprint © Atila_Pastor. House Mode features by jasonspo.
Provided as-is with no warranty. Test it with your own devices.
