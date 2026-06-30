# MentionRain

A [Vencord](https://vencord.dev) userplugin that plays a rain animation across your screen when someone mentions you with `@` in Discord.

## Features

- Triggers on direct `@user` mentions
- Triggers on replies to your messages
- Configurable drop count, duration, and color
- Lightweight — zero CPU when idle
- No external network calls, no audio, no telemetry

## Install

Vencord doesn't have an official extension marketplace for userplugins, so you install by cloning Vencord and dropping this file in.

**Prerequisites:** Node 18+, pnpm, git.

```bash
# Clone Vencord if you haven't already
git clone https://github.com/Vendicated/Vencord
cd Vencord
pnpm install

# Add this plugin
mkdir -p src/userplugins/mentionRain
curl -o src/userplugins/mentionRain/index.tsx https://raw.githubusercontent.com/starkdcc/mentionrain/main/index.tsx

# Build and inject
pnpm build
pnpm inject
```

Restart Discord. Open **User Settings → Vencord → Plugins**, search for **MentionRain**, and toggle it on.

## Settings

| Setting | Default | Description |
|---|---|---|
| `drops` | 80 | How many raindrops fall per shower |
| `seconds` | 3 | How long the shower lasts |
| `color` | `rgba(170, 215, 255, 0.85)` | Any valid CSS color string |

Try `#ffd700` for golden, `#ff8fb1` for sakura pink, `#80ff80` for matrix green.

## How it works

The plugin subscribes to `MESSAGE_CREATE` events through Vencord's `FluxDispatcher`. When a message arrives that includes the current user's ID in its `mentions` array, the plugin spawns a fullscreen `<canvas>` element layered over the Discord client and animates raindrops falling for the configured duration. The canvas is removed when the shower ends.

Each shower uses depth-based parallax (drops at different "distances" move at different speeds, sizes, and opacities), a soft glow via `shadowBlur`, and splash particles at the bottom edge.

## Compatibility

Tested on:
- Vencord 1.14.x desktop
- Vencord Web extension (Chrome, Edge, Firefox)

## License

GPL-3.0-or-later. Same license as Vencord itself.
