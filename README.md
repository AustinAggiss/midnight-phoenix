# Midnight for Discord Phoenix

A native **Discord Phoenix** port of [refact0r's Midnight](https://github.com/refact0r/midnight-discord) built for [Sunbird](https://github.com/sunbird-tools/sunbird), featuring rounded floating panels, uniform gutters, hover-highlighted borders, macOS-style window dots, and live-customizable Sunbird parameters.

Includes two standalone variants:

- **[`midnight.theme.css`](./midnight.theme.css)** — Classic Midnight palette (`#16181d` recessed panels, `#1c1f26` cool blue-slate canvas, `#46aec5` cyan accent, pastel semantic colors).
- **[`midnight-oled.theme.css`](./midnight-oled.theme.css)** — Original Discord OLED Black (Onyx) palette (`#000000` pure black panels, `#070709` Onyx canvas, `#121214` elevated inputs/cards, `#5865f2` Discord Blurple accent, native Discord status colors).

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
2. Download [`midnight.theme.css`](./midnight.theme.css) and/or [`midnight-oled.theme.css`](./midnight-oled.theme.css) and copy them into your Sunbird `themes` folder:
   - **Linux:** `~/.local/share/discord-phoenix/sunbird/themes/`
   - **Windows:** `%APPDATA%\discord-phoenix\sunbird\themes\`
   - **macOS:** `~/Library/Application Support/discord-phoenix/sunbird/themes/`
3. Open **Discord Phoenix (via Sunbird)** → **Settings** → **Sunbird** → **Themes**, and select **Midnight** or **Midnight OLED**.
4. *(Optional)* Install the [Figtree](https://fonts.google.com/specimen/Figtree) font family on your system and restart Discord Phoenix for Midnight's typography.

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
