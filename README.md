# BetterDiscord Themes

Custom CSS themes for BetterDiscord — hand-tuned selectors and palettes for a cleaner, more characterful Discord.

## Included themes

| Theme | File | Vibe |
| --- | --- | --- |
| **NXE_360** | [`themes/NXE_360.theme.css`](themes/NXE_360.theme.css) | Compact recreation of the classic Xbox 360 NXE dashboard — lime-on-charcoal palette, glows, and dashboard-style cards. |
| **Portheon Dark Gold** | [`themes/portheon-dark-gold.theme.css`](themes/portheon-dark-gold.theme.css) | Clean dark charcoal with warm gold accents, bright yellow mentions, and rounded square avatars. |
| **OpenCode Burnt Orange** | [`themes/opencode-burnt-orange.theme.css`](themes/opencode-burnt-orange.theme.css) | Sleek matte charcoal inspired by OpenCode — burnt orange accents, warm neutral surfaces, and calm focus states. |

## Install

1. Install [BetterDiscord](https://betterdiscord.app/) if you haven't already.
2. Open **Settings → Themes → Open Themes Folder**.
3. Copy the `.theme.css` file(s) from [`themes/`](themes/) into that folder.
4. Return to **Settings → Themes** and enable **one** theme at a time (they override the same Discord surfaces).

## UX & accessibility pass

Both themes were tuned for everyday readability and usability while keeping their identity:

- **Readable hierarchy**: brighter muted text, clearer headers, link/code block contrast, and slightly looser message line-height.
- **Never hide controls**: the NXE bottom user panel is always visible instead of fading in on hover.
- **Calm hover states**: channel rows no longer reflow on hover, selected rows use an inset accent bar instead of shifting content, and glows are subtler.
- **Keyboard friendly**: visible `:focus-visible` rings on buttons, links, inputs, menus, and sidebar rows; popout/menu items highlight on keyboard focus too.
- **Motion preferences**: transitions and pop-in animations respect `prefers-reduced-motion`.
- **Consistent chrome**: themed slim scrollbars, text selection color, tooltips, popouts, menus, chat input focus states, and unread badges.
- **Tighter selectors**: mention styling is scoped to `[class*="mention_"], .mention` so it no longer leaks onto unrelated elements.

## How these are built

- Pure CSS overrides using BetterDiscord's `--variable` theming layer plus targeted selectors for Discord's class names.
- Written and adjusted by inspecting the live interface and iterating on layout, color, and hierarchy.
- Kept as single-file themes so they are easy to read, tweak, and share.

## Notes

- Discord ships frequent UI updates, so class-based selectors may need occasional touch-ups.
- Tested on desktop Discord with BetterDiscord. Use at your own discretion.
