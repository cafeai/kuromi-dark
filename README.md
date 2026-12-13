# Kuromi Dark for Cafe Code

![Kuromi title bar artwork](art/title.webp)

Kuromi naps in the Tasks sidebar and wakes up when a prompt runs. A faint diamond grid keeps table borders easy to follow. Twin Stars frame your messages, with little pixel charms on tool calls and the composer.

## Install on desktop

1. [Download Kuromi Dark](https://github.com/saltacc/kuromi-dark/releases/latest/download/kuromi-dark.cafe-plugin.json). Keep the file as JSON.
2. In **Settings → Plugins**, choose **Import plugin** and select the downloaded file.
3. Try **Play** on the Companion card to see Kuromi wake up. The preview runs locally without sending a prompt.
4. Choose **Install**, then turn on **Kuromi Dark**. Select **Dark** under **Appearance** if you use a light system theme.

Use a Cafe Code build with visual layers and plugin preview cards. To update a file install, import the newer JSON, choose **Replace**, then turn the theme back on.

## Import from Git

In the experimental package importer, choose **Add plugin** and enter the repository URL. Leave the subfolder empty.

```text
https://github.com/saltacc/kuromi-dark
```

The importer reads [manifest.json](manifest.json) at the repository root and checks version tags such as `v1.2.0`. The [plugin ZIP](https://github.com/saltacc/kuromi-dark/releases/latest/download/kuromi-dark.cafe-plugin.zip) has the same layout. If your Plugins page only offers a file picker, use the desktop JSON above.

## Customize the theme

| File | What to edit |
| --- | --- |
| [palette.json](palette.json) | Canvas, panel, sidebar, text and accent colors |
| [theme.json](theme.json) | Grid, typography, controls and sprite assignments |
| [art/](art/) | Title strip, stars, spinner and corner charms |
| [companion/](companion/) | Resting artwork, wake-up sequence, awake poses and return to sleep |
| [visuals.json](visuals.json) | Twin Stars, sent messages and attachment borders |
| [preview.json](preview.json) | Companion and Conversation sample cards |

The theme contains local artwork and declarative settings. Cafe handles the animation timing and reduced motion.

This is an unofficial fan theme. Kuromi belongs to Sanrio.
