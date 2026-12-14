# Kuromi Dark for Cafe Code

![Kuromi title bar artwork](art/title.webp)

Kuromi naps in the Tasks sidebar and wakes up when a prompt runs. When the task list presses down, she folds her ears, rests her chin on her paws and gives the checklist a nervous glance. A faint diamond grid keeps table borders easy to follow. Twin Stars frame your messages, with little pixel charms on tool calls and the composer.

## Reactions

- Watch the top edge of the composer. Linked stars appear while connecting, a paper plane carries a steer, a wand taps for tools, a key asks for approval and a speech bubble marks a question.
- During compaction, a stack of notes folds into a heart-sealed letter. A winged heart lands after a successful reply. Stopping leaves a bandaged heart. An error shakes a broken one.
- In the Tasks rail, a crystal ball floats during reasoning, a quill writes replies and a crescent rocks during a rest. A little winged heart keeps watch over background tasks and a pair of stars follows active subagents.
- A warm stripe marks low quota. Each chat uses only the states Cafe reports. Some providers announce compaction only at the end, and others don't report it. Reduced motion keeps the charms still.

## Install on desktop

1. Open **Settings → Plugins** and import from Git using `https://github.com/cafeai/kuromi-dark`. Leave the subfolder empty.
2. Try **Play** on the preview cards to see a few reactions without sending a prompt.
3. Choose **Install** or **Replace**, enable **Kuromi Dark** and select **Dark** under **Appearance**.
4. Dock Tasks beside a conversation to see the companion. She ducks under the divider when the list fills up.

Version 1.4.1 uses a solid pixel heart for completed tasks and other `circle-check` icons in dark mode. When updating from 1.4.0, review the new icon in **Settings → Plugins**, choose **Replace**, then enable Kuromi Dark again.

Version 1.4.1 requires a Cafe Code build with the new thread states. For older builds, use [1.3.1](https://github.com/cafeai/kuromi-dark/tree/v1.3.1). The original artwork comes from [saltacc/kuromi-dark](https://github.com/saltacc/kuromi-dark).

## Build a ZIP

The [manifest](manifest.json) lives at the repository root. To package a committed change, run this from the checkout.

```sh
git archive --format=zip --output=../kuromi-dark.cafe-plugin.zip HEAD
```

Import the ZIP to test local changes. Git installs follow stable version tags matching the manifest, so edits in the checkout require a new import or a tagged update.

## Customize the theme

| File | What to edit |
| --- | --- |
| [palette.json](palette.json) | Canvas, panel, sidebar, text and accent colors |
| [theme.json](theme.json) | Grid, typography, controls and sprite assignments |
| [art/](art/) | Title strip, stars, spinner and corner charms |
| [companion/](companion/) | Resting artwork, wake-up sequence, awake poses, return to sleep and [the three compact poses](companion/pressed.json) |
| [visuals.json](visuals.json) | Reaction sprites, motion frames, borders and Twin Stars |
| [preview.json](preview.json) | Local preview cards for thinking, compaction, background work and completion |

The theme contains local artwork and declarative settings. Cafe handles the animation timing and reduced motion.

This is an unofficial fan theme. Kuromi belongs to Sanrio.
