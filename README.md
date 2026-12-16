# BetterDiscord Themes

Custom CSS themes for BetterDiscord — hand-tuned selectors and palettes for a cleaner, more characterful Discord.

## Included themes

| Theme | File | Vibe |
| --- | --- | --- |
| **NXE_360** | [`themes/NXE_360.theme.css`](themes/NXE_360.theme.css) | Compact recreation of the classic Xbox 360 NXE dashboard — lime-on-charcoal palette, glows, and dashboard-style cards. |
| **Portheon Dark Gold** | [`themes/portheon-dark-gold.theme.css`](themes/portheon-dark-gold.theme.css) | Clean dark charcoal with warm gold accents, bright yellow mentions, and rounded square avatars. |

## Install

1. Install [BetterDiscord](https://betterdiscord.app/) if you haven't already.
2. Open **Settings → Themes → Open Themes Folder**.
3. Copy the `.theme.css` file(s) from [`themes/`](themes/) into that folder.
4. Return to **Settings → Themes** and enable the theme.

## How these are built

- Pure CSS overrides using BetterDiscord's `--variable` theming layer plus targeted selectors for Discord's class names.
- Written and adjusted by inspecting the live interface and iterating on layout, color, and hierarchy.
- Kept as single-file themes so they are easy to read, tweak, and share.

## Notes

- Discord ships frequent UI updates, so class-based selectors may need occasional touch-ups.
- Tested on desktop Discord with BetterDiscord. Use at your own discretion.
