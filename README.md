# Nightfall Custom

A Mailspring theme based on the bundled **Nightfall** theme.

It keeps Nightfall's dusk gradient, colored icons, and dark mail cards, then:

- Uses a dark purple Compose button
- Moves minimize, maximize, and close to the right of the toolbar, after the hamburger
- Shows the taller three-line message row at every list width, so each conversation includes the sender, subject, and preview

## Install

1. Download this repository as a ZIP, or clone it.
2. In Mailspring, choose **Mailspring > Install New Theme...** (or **Edit > Install Theme...**) and select the theme folder.
3. Open **Preferences > Appearance > Change Theme...** and pick **Nightfall Custom**.
4. Restart Mailspring so the message list picks up the three-line row height.

You can also copy or symlink the folder to:

| OS | Location |
| --- | --- |
| macOS | `~/Library/Application Support/Mailspring/packages/theme-nightfall-custom` |
| Linux | `~/.config/Mailspring/packages/theme-nightfall-custom` |
| Windows | `%APPDATA%\Mailspring\packages\theme-nightfall-custom` |

<img width="1734" height="878" alt="Screenshot" src="https://github.com/user-attachments/assets/5d295fa5-89a9-4895-8af8-12b21fc7c6ae" />


## Customize

Nightfall's palette lives in `styles/ui-variables.less`. Layout changes are at the bottom of `styles/index.less`:

- `@compose-bg` sets the Compose button color
- `--thread-list-item-height-narrow` controls the three-line row height
- The window controls are pinned to the far right as minimize, maximize, close

## License

GPL-3.0. This theme copies Mailspring's bundled Nightfall and Daybreak styles.
