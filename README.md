# Sakura Lake — Discord / Vencord Theme

An animated 4K day/night cherry blossom lake theme for **Discord** (via [Vencord](https://vencord.dev/) or Vesktop), featuring drifting vector petals, shimmering water glints, adaptive main-menu vs. chat backdrop tints, and frosted glass activity cards.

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
- **Backdrop Tints:** Lighter tint on the Friends / main menu (`0.35` night / `0.4` day) and a darker tint inside chats (`0.8` night / `0.9` day) with a smooth `0.5s` fade.
- **Activity Cards:** Frosted sakura-tinted glass cards for Friends **Active Now**, server **Member List** activity cards, and non-Nitro user profile popouts.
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
}
```
