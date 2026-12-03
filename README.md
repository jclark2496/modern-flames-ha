<h1 id="modern-flames-cards">
  <picture>
    <source media="(max-width: 650px) and (prefers-color-scheme: dark)" srcset="docs/readme/cover-mobile-dark.jpg">
    <source media="(max-width: 650px)" srcset="docs/readme/cover-mobile-light.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/cover-dark.jpg">
    <img src="docs/readme/cover-light.jpg" alt="Modern Flames cards for Home Assistant: Hearth cards in the minimal glow style beside the same cards with live fire">
  </picture>
</h1>

**Modern Flames cards are Home Assistant dashboard cards for Modern Flames Wi-Fi fireplaces.** They run against fireplaces connected locally through [tuya-local](https://github.com/make-all/tuya-local).

Open the dashboard on a cold evening and the fireplace card is already glowing in the same colours as the real flames, embers and downlight. Turn the heat to low, set a two-hour timer, or switch the flames to blue for a party, all from one card.

| Stage | Runs on | Tested | License |
| --- | --- | --- | --- |
| Demo, phone and real-hardware testing pending | Home Assistant 2026.9+, tuya-local 2026.8.1+, button-card (Studio needs nothing else) | Home Assistant 2026.11.2 and button-card 7.0.1, in desktop Chrome against demo fireplaces | MIT |

**[Install](#quickstart)** · [Get your fireplace into Home Assistant first](docs/INTEGRATION.md) · [Card guide on forkthis](https://forkthis.ai/docs/modern-flames-cards/) · [Fireplace setup guide on forkthis](https://forkthis.ai/docs/modern-flames-home-assistant/)

## What it can do

- **Power and heat.** Turn the fireplace on (flames only) or off, and cycle the heater Off → Low → High. The card shows the room temperature, and the target temperature whenever the heater is running.
- **Colours.** See the flame, ember and downlight colours at a glance. Tap a zone for Home Assistant's colour picker, or pick a swatch on the Studio card.
- **Scenes, speed and timer.** Step through the fireplace's 11 scenes, the 4 flame motor speeds and the off timer. Hold any button for the full Home Assistant dialog.
- **Four layouts.** A hero card, a slim chip row, an overview tile for a grid, and an all-in-one Studio card with a demo mode.
- **Yours to style.** Pick the look, the buttons, the corner radius, a compact size, fixed preview colours and brightness, or switch animation off entirely for slow wall tablets.

### Two looks

| Minimal glow (default) | Live fire |
| --- | --- |
| A soft, slowly drifting gradient in your flame and ember colours, with a thin ember line. No drawn flames. Calm, Apple Home or Nest style, and nearly free on CPU. | A real-time WebGL flame drawn from your flame colour, ember colour and flame speed. Capped at 30 fps, paused when off-screen, and it falls back to the glow on devices without WebGL. |
| `flame_style: glow` | `flame_style: shader` |

<p align="center"><img src="docs/motion.gif" width="832" alt="Five seconds of the Hearth card: minimal glow on the left, live fire on the right"></p>

Both looks follow the fireplace live: colours, brightness, fade and jump scenes, and the flame motor speed. When the fireplace is off, the card goes dark.

### The cards

| Card | What it is | Needs |
| --- | --- | --- |
| **Hearth** | Hero card: big flame preview with name, status and temperature, the three colour zones, then Power, Heat, Scene, Timer and Speed buttons. | button-card |
| **Ember Chips** | One slim pill per fireplace: a tiny glowing orb, name and status, then Power, Heat and Scene. Follows your light or dark theme. | button-card |
| **Fireside Overview** | One tile per fireplace for a grid, with heat and timer badges. Tap for details, hold to turn on or off. | button-card |
| **Studio** | Every control in one card: heat, target stepper, colour swatches, scenes, flame speed and timer. Has a demo mode. | `modern-flames-card.js` only |

## See it

| Hearth: glow | Hearth: live fire |
| --- | --- |
| <img src="docs/hearth-glow.jpg" width="360" alt="Three Hearth cards in the minimal glow style: orange, blue and pink-gold"> | <img src="docs/hearth-shader.jpg" width="360" alt="The same three Hearth cards with live fire"> |

| Fireside Overview: glow | Fireside Overview: live fire |
| --- | --- |
| <img src="docs/fireside-glow.jpg" width="360" alt="Four overview tiles in the glow style, one fireplace off"> | <img src="docs/fireside-shader.jpg" width="360" alt="Four overview tiles with live fire"> |

| Studio: glow | Studio: live fire |
| --- | --- |
| <img src="docs/studio-glow.jpg" width="360" alt="Studio card with the glow style"> | <img src="docs/studio-shader.jpg" width="360" alt="Studio card with live fire"> |

<details>
<summary>Ember Chips, customised cards and the illustrated extra</summary>

| Ember Chips (dark and light theme) | Customised |
| --- | --- |
| <img src="docs/ember-chips-dark.png" width="360" alt="Ember chips on a dark theme"><br><img src="docs/ember-chips-light.png" width="360" alt="Ember chips on a light theme"> | <img src="docs/customised.jpg" width="300" alt="A compact Hearth card with three buttons, a live fire card without the zone row, and a card with fixed colours"><br><img src="docs/studio-compact.jpg" width="300" alt="Compact Studio card with live fire"> |

**Illustrated** (`flame_style: illustrated`) keeps the earlier hand-drawn SVG flames for anyone who likes them:

<img src="docs/hearth-illustrated.jpg" width="300" alt="Hearth cards with illustrated SVG flames">

</details>

Every screenshot uses the fake fireplaces in [`demo/`](demo/) on a test install, so nothing real was switched to take them.

<a id="install"></a>

## Quickstart

### Requirements

- **A Modern Flames fireplace in Home Assistant** through [tuya-local](https://github.com/make-all/tuya-local), 2026.8.1 or newer, using the *Modern Flames Landscape Pro Slim* device profile. Not there yet? Follow the **[integration guide](docs/INTEGRATION.md)**.
- **Home Assistant** 2026.9 or newer. Tested on 2026.11.2.
- **[button-card](https://github.com/custom-cards/button-card)** from HACS for Hearth, Ember Chips and Fireside Overview. Tested with 7.0.1. Studio needs nothing else.
- **Live fire** needs WebGL, which every current browser and the Companion apps have. Without it the card shows the glow instead.

### Hearth, Ember Chips and Fireside Overview (button-card templates)

1. Install **button-card** from HACS and refresh your browser.
2. Open your dashboard → ⋮ → **Edit dashboard** → ⋮ → **Raw configuration editor**.
3. Paste everything from [`button-card/modern-flames-templates.yaml`](button-card/modern-flames-templates.yaml) at the top. If you already have a `button_card_templates:` section, paste only the templates under it.
4. Add a card (**Manual**) and set your fireplace's climate entity:

```yaml
type: custom:button-card
template: modern_flames_hearth        # or modern_flames_chips / modern_flames_tile
entity: climate.living_room_fireplace
variables:
  flame_style: shader                 # leave out for the minimal glow
```

Overview grid:

```yaml
type: grid
columns: 2
square: false
cards:
  - type: custom:button-card
    template: modern_flames_tile
    entity: climate.living_room_fireplace
  - type: custom:button-card
    template: modern_flames_tile
    entity: climate.patio_fireplace
```

### Studio card

**Through HACS (custom repository):** HACS → ⋮ → **Custom repositories** → add `https://github.com/jclark2496/modern-flames-ha`, type **Dashboard**. Install **Modern Flames Card** and refresh. HACS adds the resource for you.

**Manually:**

1. Copy [`dist/modern-flames-card.js`](dist/modern-flames-card.js) to `/config/www/modern-flames-card.js`.
2. **Settings → Dashboards → ⋮ → Resources → Add resource**: `/local/modern-flames-card.js`, type **JavaScript module**. Refresh.

Then add the card:

```yaml
type: custom:modern-flames-card
entity: climate.living_room_fireplace
flame_style: glow          # or shader
# demo: true               # try it with no fireplace; nothing is sent to Home Assistant
```

More in [`examples/`](examples/).

### Try it without a fireplace

[`demo/custom_components/modern_flames_demo`](demo/) makes fake fireplaces with exactly tuya-local's entities, for a **test** install. [`examples/demo-dashboard.yaml`](examples/demo-dashboard.yaml) is a YAML dashboard with every card and style. See [demo/README.md](demo/README.md).

## How it’s built

- **One shared flame preview.** The preview is one function, `mfStage`, in [`src/stage.js`](src/stage.js) and [`src/stage.css`](src/stage.css). The live fire is a small WebGL element in [`src/fire.js`](src/fire.js). `tools/build.py` copies all three into the button-card templates and the Studio card, so every card draws the same flame.
- **Two ways to ship.** Hearth, Ember Chips and Fireside Overview are button-card templates in [`button-card/modern-flames-templates.yaml`](button-card/modern-flames-templates.yaml). Studio is a standalone custom element, [`dist/modern-flames-card.js`](dist/modern-flames-card.js), with no dependencies and no build step, which HACS installs as a dashboard resource.
- **A fake fireplace for testing.** [`demo/`](demo/) is a tiny custom integration that creates fireplaces with the same entities tuya-local makes, and `tools/gen_demo_dashboard.py` builds a dashboard with every card and style on top of it.

### How the controls map to the fireplace

- **Power** sets the climate to `fan_only` (flames on, no heat) or `off`. Off powers down the whole unit, lights included; the fireplace has one power switch.
- **Heat** cycles the climate fan mode: off → low → high. Low or high means the heater is running, which Home Assistant shows as `heat`.
- **Scene, Timer and Speed** step to the next option. Hold any button for the full dialog.
- **Colour zones**: a zone is "off" at brightness 0; the unit has no separate zone switches. With **Sync lights** on, the fireplace changes all three zones together.
- **Target temperature** only exists while heating. Studio's stepper is clamped to the unit's range (50–85 °F).
- The room temperature comes from the fireplace's own sensor, which reads warm while it runs.

### Performance

| Style | Download | CPU |
| --- | --- | --- |
| Glow | under 1 KB of CSS | lowest: three slow CSS transforms |
| Live fire | about 3 KB gzipped of WebGL code | higher, depends on the GPU. 30 fps cap, rendered below screen resolution, paused off-screen and in background tabs |
| Illustrated | none extra | highest: many animated SVG layers |

On a slow wall tablet, use `glow` or set `realistic: false`. The whole Studio card is about 12 KB gzipped.

## One design decision

**A calm glow by default, live fire as an option.** The default preview is a slowly drifting gradient in your flame and ember colours that costs almost nothing on CPU, so it suits a wall tablet that stays on all evening. Live fire is one line away (`flame_style: shader`), capped at 30 fps and paused off-screen, and it falls back to the glow on a device without WebGL. Both follow the fireplace live, so the card matches the room either way.

## Make it yours

Button-card options go under `variables:`. Studio options go at the top level of the card.

| Option | Cards | Default | What it does |
| --- | --- | --- | --- |
| `flame_style` | all | `glow` | `glow`, `shader` (live fire) or `illustrated` |
| `realistic` | all | `true` | `false` stops all animation and shows a still frame, for low-power wall tablets |
| `intensity` | all | `1` | preview brightness, `0.2`–`1.6`. Only the picture changes, not the fireplace |
| `speed_sync` | all | `true` | `false` runs the preview at a calm fixed pace instead of following the flame motor speed |
| `colors` | all | live colours | fixed preview colours, e.g. `{flame: '#ff6a00', embers: '#ff2a00', downlight: '#ffb028'}` |
| `entities` | all | from the prefix | point at entities with other names: `flame`, `embers`, `downlight`, `scene`, `speed`, `timer`, `remaining`, `sync` |
| `prefix` | all | from the climate entity | the shared entity prefix, e.g. `living_room_fireplace` |
| `title` / `name` | all | friendly name without "Fireplace" | display name (`title` on button-card, `name` on Studio) |
| `radius` | Hearth, Fireside, Studio | `26px` / `22px` / `28px` | corner radius |
| `compact` | Hearth, Fireside, Studio | `false` | shorter flame area. Hearth also drops the colour-zone row; Studio shows heat, target, speed and timer only |
| `controls` | Hearth | `[power, heat, scene, timer, speed]` | which buttons, in order. Any of `power heat scene timer speed sync` |
| `show_zones` | Hearth | `true` | show the Flame / Embers / Downlight row |
| `tile_height` | Fireside | `200px` (`150px` compact) | tile height |
| `show` | Studio | all sections | any of `heat target colors scene speed timer` |
| `demo` | Studio | `false` | runs on fake local state and sends nothing |

**Theme variables.** Set these in your Home Assistant theme to restyle every card at once: `--mf-radius` (corners), `--mf-card-bg` (card background), `--mf-control-bg` (button background), `--mf-control-radius` (button corners) and `--mf-text` (Studio text colour).

```yaml
# themes/my_theme.yaml
my_theme:
  mf-radius: 16px
  mf-card-bg: "#101418"
  mf-control-bg: "rgba(255,255,255,.05)"
```

### Customising the code

Edit the flame preview in [`src/stage.js`](src/stage.js) and [`src/stage.css`](src/stage.css), or the live fire in [`src/fire.js`](src/fire.js). Then run `python3 tools/build.py` to copy them into the button-card templates and the Studio card. `python3 tools/gen_demo_dashboard.py` rebuilds the demo dashboard.

## Known limits

- **Tested on a desktop, against fake fireplaces.** These were tested in desktop Chrome against demo fireplaces. Phone, tablet and real-hardware testing is still pending.
- **One profile.** The cards expect the entities tuya-local creates with the *Modern Flames Landscape Pro Slim* profile. Other names work through `prefix` or `entities`.
- **Off means all off.** The fireplace has one power switch, so turning it off also turns off the lights.

## FAQ

**A card says "Custom element doesn't exist: button-card".** Install button-card from HACS and refresh the browser or the Companion app's frontend cache.

**The card says "Entity not found", or a zone never lights.** Your entity names differ from `light.<prefix>_flame` and friends. Set `prefix`, or map each one with `entities`.

**Live fire shows the glow instead.** That browser has no WebGL (or it's switched off). Everything else still works.

**The temperatures look wrong.** Set the fireplace's temperature unit to match Home Assistant. The [integration guide](docs/INTEGRATION.md#tips) shows how.

## Credits and license

Free to use and adapt under the [MIT License](LICENSE). Thanks to [tuya-local](https://github.com/make-all/tuya-local) by make-all and contributors, which does all the local device work, including the Landscape Pro Slim profile from [PR #5739](https://github.com/make-all/tuya-local/pull/5739), and to [button-card](https://github.com/custom-cards/button-card) by RomRider and contributors.

An independent community project. Modern Flames is a trademark of its owner; this project isn't affiliated with or endorsed by Modern Flames, Tuya or Home Assistant. Buttons on these cards send real commands to your fireplace, including heat.

---

<p><img src="docs/readme/fork.svg" width="18" height="18" alt=""> <b>Part of <a href="https://forkthis.ai/">forkthis</a></b> · projects and proofs of concept · <a href="https://forkthis.ai/docs/modern-flames-cards/">Modern Flames cards guide</a></p>
