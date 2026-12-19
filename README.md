# Midnight for Discord Phoenix

A native **Discord Phoenix** port of [refact0r's Midnight](https://github.com/refact0r/midnight-discord) built for [Sunbird](https://github.com/sunbird-tools/sunbird), featuring rounded floating panels, uniform gutters, hover-highlighted borders, macOS-style window dots, and live-customizable Sunbird parameters.

Includes three standalone variants (plus a live `matugen` template for Dux Modular Shell):

- **[`midnight.theme.css`](./midnight.theme.css)** — Classic Midnight palette (`#16181d` recessed panels, `#1c1f26` cool blue-slate canvas, `#46aec5` cyan accent, pastel semantic colors).
- **[`midnight-oled.theme.css`](./midnight-oled.theme.css)** — Original Discord OLED Black (Onyx) palette (`#000000` pure black panels, `#070709` Onyx canvas, `#121214` elevated inputs/cards, `#5865f2` Discord Blurple accent, native Discord status colors).
- **[`midnight-dms.theme.css`](./midnight-dms.theme.css)** — Midnight DMS variant using an elevated-panel Material Design 3 palette (dark outer gutters, elevated floating cards, recessed composer/search inputs, compact tiling-WM top gap). Pairs with **[`matugen/midnight-dms.theme.css`](./matugen/midnight-dms.theme.css)** for automatic live recoloring with [Dux Modular Shell (DMS)](https://github.com/duxlabs-dev/dux-shell) / `matugen`.

---

## Previews

### Midnight (Classic)

| Server Channel | Friends (3-Card Split) |
| :---: | :---: |
| ![Midnight Channel Preview](./previews/midnight-channel.png) | ![Midnight Friends Preview](./previews/midnight-friends.png) |

### Midnight OLED (Discord Onyx)

| Server Channel | Friends (3-Card Split) |
| :---: | :---: |
| ![Midnight OLED Channel Preview](./previews/midnight-oled-channel.png) | ![Midnight OLED Friends Preview](./previews/midnight-oled-friends.png) |

---

## Features

- **Floating-panel GPUI layout:** Server rail, channel/DM sidebar, user panel, channel header, chat pane, member list, and 3-card Friends view (`Header`, `Friends List`, `Active Now`) separated by crisp uniform gutters with subtle hover borders.
- **Live Sunbird customization (`@param`):**
  - **Panel gap:** `4px` – `18px` (default `12px`)
  - **Corners:** `0px` – `24px` (default `16px`)
  - **Accent color:** Any color (defaults: `#46aec5` for Midnight, `#5865f2` for Midnight OLED)
- **Clean chrome:** Minimal top strip with yellow / green / red macOS-style window control dots, hidden nav arrows and bug-reporter clutter, centered server icons with visible unread/selected pills, Home separator, and a compact `48px` rounded message box.
- **Figtree typography:** Automatically maps Discord's UI font (`gg sans`) to locally installed **Figtree** if present (falls back cleanly to Discord's default font otherwise).

---

## Installation

1. Install **[Sunbird](https://github.com/sunbird-tools/sunbird)** for Discord Phoenix.
2. Download [`midnight.theme.css`](./midnight.theme.css), [`midnight-oled.theme.css`](./midnight-oled.theme.css), and/or [`midnight-dms.theme.css`](./midnight-dms.theme.css) and copy them into your Sunbird `themes` folder:
   - **Linux:** `~/.local/share/discord-phoenix/sunbird/themes/`
   - **Windows:** `%APPDATA%\discord-phoenix\sunbird\themes\`
   - **macOS:** `~/Library/Application Support/discord-phoenix/sunbird/themes/`
3. Open **Discord Phoenix (via Sunbird)** → **Settings** → **Sunbird** → **Themes**, and select **Midnight**, **Midnight OLED**, or **Midnight (DMS)**.
4. *(Optional)* Install the [Figtree](https://fonts.google.com/specimen/Figtree) font family on your system and restart Discord Phoenix for Midnight's typography. *(On Linux/fontconfig, prefer static weights like `Medium` / `SemiBold` / `Bold` over the variable TTF, whose default axis weight is `300 Light`.)*

### Dux Modular Shell (DMS) / `matugen` Auto-Switching

To keep **Midnight (DMS)** automatically synced with your desktop theme/wallpaper on Dux Modular Shell (or any `matugen` setup):

1. Copy [`matugen/midnight-dms.theme.css`](./matugen/midnight-dms.theme.css) to `~/.config/matugen/templates/midnight-dms.theme.css`.
2. Add a template block to `~/.config/matugen/config.toml` (using your absolute home path — `matugen` does not expand `~`):

```toml
[templates.sunbird_midnight]
input_path = '/home/<user>/.config/matugen/templates/midnight-dms.theme.css'
output_path = '/home/<user>/.local/share/discord-phoenix/sunbird/themes/midnight-dms.theme.css'
```

3. Select **Midnight (DMS)** in Sunbird's **Themes** tab. Sunbird watches the active `.theme.css` file every ~600ms, so changing your wallpaper or DMS color scheme recolors Discord Phoenix live with no restart.

---

## Known Discord Phoenix / Sunbird Limits

Because Discord Phoenix renders natively with GPUI rather than Electron/DOM, a few details differ intentionally from the original Vencord/BetterDiscord CSS:

- Window control dots and the Inbox button remain in the top title strip rather than reparenting inside the channel/Friends header card.
- The Home button keeps Discord's native logo SVG instead of swapping in Midnight's crescent-moon SVG mask.
- The server rail uses Phoenix's native `72px` width so icons remain centered without clipping left-edge unread/selected pills.

---

## Credits

- Original Midnight theme design by **[refact0r](https://github.com/refact0r/midnight-discord)**.
- Built for **[Sunbird](https://github.com/sunbird-tools/sunbird)**'s GPUI theme & element-rule engine.
- Licensed under the [MIT License](./LICENSE).
