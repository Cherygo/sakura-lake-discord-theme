# Zero Two for Vencord

[Download both themes](Zero-Two-Vencord.zip) and extract them, or use either file below. Each theme works offline and includes a 3840 × 2160 AVIF wallpaper, two CSS animation layers and a custom Home icon.

| Theme | Artwork | Motion |
| --- | --- | --- |
| [Thorn Garden](Zero-Two-Thorn-Garden.theme.css) | [Deep red roses and pink accents](art/roses-4K.jpg) | Crimson petals and soft points of light |
| [Phantom Signal](Zero-Two-Phantom-Signal.theme.css) | [Midnight blue and cyan accents](art/signal-4K.jpg) | A faint scanline and reflections on the lake |

## Install

For automatic updates, use the [online theme URLs](../README.md#online-installation). To install offline, follow these steps.

1. Open Discord’s **User Settings → Vencord → Themes → Local Themes → Open Themes Folder**.
2. Copy either or both `.theme.css` files into that folder. Each file contains everything it needs.
3. Choose **Load missing Themes** if needed. Enable one Zero Two theme at a time and turn off other full themes such as Sakura Lake.

Dark, Darker and Midnight use the dark palette. Light uses lighter surfaces over the same artwork. The animations use two layers to keep Discord responsive.

## Adjust the wallpaper

To pause motion, paste the following into QuickCSS. Delete the rule to resume. Reduced motion also disables both layers automatically.

```css
:root { --zt-motion: none !important; }
```

In dark mode, Thorn Garden uses a 40% base tint and a 76% total chat tint. Phantom Signal uses 20% and 60%. Lower a value to show more of the artwork, or raise it for more contrast. The chat tint cannot go below the base tint.

This optional QuickCSS example sets the base tint to 45% and the total chat tint to 80%. Remove existing tint overrides to see the new defaults.

```css
:root {
    --zt-dark-tint: .45 !important;
    --zt-dark-chat: .80 !important;
}
```

The light equivalents are `--zt-light-tint` and `--zt-light-chat`. Remove overrides to return to the values chosen for each wallpaper.

## Rebuild

Run `node src/build.mjs` from this folder. The build uses Node’s standard library. Edit [base.css](src/base.css) for shared contrast and motion, [surfaces.css](src/surfaces.css) for Discord UI, and [roses.css](src/roses.css) or [signal.css](src/signal.css) for each palette and animation. Rebuild both files after edits.

To refresh the download after rebuilding, run `zip -j Zero-Two-Vencord.zip Zero-Two-*.theme.css` and check it with `unzip -t Zero-Two-Vencord.zip`.

The AVIF assets in `src/` were encoded from the matching gallery JPEGs using Sharp 0.35.6 with quality 68, 4:4:4 chroma and effort 5. Only artwork changes need re-encoding. The shared Discord rules were adapted from [Sakura Lake v1.3.0](https://github.com/Cherygo/vencord-themes/tree/2ac110bb1f3e684f757caaa79e9e8765b9d94a7c).
