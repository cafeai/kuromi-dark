# Kuromi Dark for Cafe Code

![Kuromi title bar artwork](art/title.webp)

Kuromi naps in the Tasks sidebar and wakes up when a prompt runs. When the task list presses down, she folds her ears, rests her chin on her paws and gives the checklist a nervous glance. A faint diamond grid keeps table borders easy to follow. Twin Stars frame your messages, with little pixel charms on tool calls and the composer.

## Install on desktop

1. [Download the Kuromi Dark ZIP](https://github.com/saltacc/kuromi-dark/releases/latest/download/kuromi-dark.cafe-plugin.zip). Leave the archive zipped.
2. Open **Settings → Plugins → Import plugin ZIP** in Cafe Code and choose the download.
3. Try **Play** on the Companion card to see Kuromi wake up. The preview runs locally without sending a prompt.
4. Choose **Install** or **Replace**, then enable **Kuromi Dark**. Select **Dark** under **Appearance** if your system uses a light theme.

Use a Cafe Code build with ZIP imports and compact companion poses. To see the compact pose in a chat, dock Tasks beside the conversation. As the list fills up, Kuromi ducks under the divider. The tasks scroll above her. Make room and she resumes her usual pose.

## Build a ZIP

The [manifest](manifest.json) lives at the repository root. To package a committed change, run this from the checkout.

```sh
git archive --format=zip --output=../kuromi-dark.cafe-plugin.zip HEAD
```

The experimental Git importer also reads this layout. Use `https://github.com/saltacc/kuromi-dark` with the subfolder field empty. Stable version tags match the version in the manifest.

## Customize the theme

| File | What to edit |
| --- | --- |
| [palette.json](palette.json) | Canvas, panel, sidebar, text and accent colors |
| [theme.json](theme.json) | Grid, typography, controls and sprite assignments |
| [art/](art/) | Title strip, stars, spinner and corner charms |
| [companion/](companion/) | Resting artwork, wake-up sequence, awake poses, return to sleep and [the three compact poses](companion/pressed.json) |
| [visuals.json](visuals.json) | Twin Stars, sent messages and attachment borders |
| [preview.json](preview.json) | Companion and Conversation sample cards |

The theme contains local artwork and declarative settings. Cafe handles the animation timing and reduced motion.

This is an unofficial fan theme. Kuromi belongs to Sanrio.
