# Sakura Lake — Discord / Vencord Theme

An animated 4K day/night cherry blossom lake theme for **Discord** (via [Vencord](https://vencord.dev/) or Vesktop), featuring drifting vector petals, shimmering water glints, adaptive main-menu vs. chat backdrop tints, frosted glass activity cards, and full UI coverage across settings, streams, tooltips, menus, pickers, and non-Nitro profiles.

All artwork is embedded directly inside `Sakura-Lake.theme.css` (4K `4:4:4` AVIF day/night scenes + GPU-composited static SVG petal & water-glint layers), so it works offline with zero external requests and minimal CPU/GPU overhead even on high-refresh-rate displays.

## Installation

### Local Theme (Recommended)
1. Download [`Sakura-Lake.theme.css`](./Sakura-Lake.theme.css).
2. Open Discord **User Settings → Themes → Local Themes → Open Themes Folder**.
3. Copy `Sakura-Lake.theme.css` into the folder.
4. Click **Load missing Themes** and enable **Sakura Lake**.

### Online Theme URL
In **User Settings → Themes → Online Themes**, paste:
```text
https://raw.githubusercontent.com/Cherygo/sakura-lake-discord-theme/main/Sakura-Lake.theme.css
```

## Appearance & Customization

- **Night / Day Switching:** Follows Discord's **Dark** (moonlit lake) and **Light** (sunlit lake) appearance settings automatically.
- **Backdrop Tints:** Lighter tint on the Friends / main menu (`0.35` night / `0.4` day) and a deeper tint inside chats (`0.8` night / `0.9` day) with zero root `:has()` overhead.
- **Full UI Coverage (v1.2.0):**
  - **Settings Menus:** User Settings, Server Settings, modern Settings Modal, and Vencord Settings cards/inputs.
  - **Currently Played Game & Activity Panels:** Bottom-left game/voice/listening-along dock, Active Now cards, Member List activity cards, and non-Nitro profile activity cards.
  - **Stream Framing:** Replaces pure `#000` stream pillarboxing/letterboxing black bars with a translucent Sakura Lake backdrop (`--sakura-stream-backdrop`) and soft scrim controls.
  - **Tooltips & Menus:** Lag-free server hover popups (zero `backdrop-filter`), right-click context menus/submenus, and Emoji / GIF / Sticker / Soundboard expression pickers.
  - **Non-Custom Profiles:** DM right-side user profile sidebar, popouts, and profile modals when a user has no custom Nitro theme (`.custom-user-profile-theme` is strictly preserved).
  - **Additional Surfaces:** Search sidebar/popout, Pinned/Inbox/Threads popouts, chat autocomplete, modals & Quick Switcher (`Ctrl+K`), select dropdowns, forum post cards, embeds, code blocks, toasts, and thin scrollbars.
- **Pause Animation:** Set `--sakura-motion: none;` in QuickCSS (also honors your OS reduced-motion setting automatically).

Override any variable in **Settings → Vencord → Edit QuickCSS** without modifying the file:

```css
:root {
    --sakura-night-tint: 0.35;
    --sakura-day-tint: 0.4;
    --sakura-motion: block;
}

#app-mount {
    --sakura-activity-bg: rgb(25 23 48 / 58%);
    --sakura-activity-blur: 10px;
    --sakura-activity-radius: 14px;
    --sakura-stream-backdrop: rgb(12 13 34 / 64%);
}
```
