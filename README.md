# MarkEdit-theme-duotone

[DuoTone](https://simurai.com/projects/2016/01/01/duotone-themes) Light and Dark for [MarkEdit](https://github.com/MarkEdit-app/MarkEdit).

- [CSS theme](dist/markedit-theme-duotone.css) for **MarkEdit v1.38.0+**, following the editor window's appearance and preserving font family, size, and spacing settings.
- [Legacy JavaScript theme](dist/markedit-theme-duotone.js), retained for compatibility with older builds and using [MarkEdit-theming](https://github.com/MarkEdit-app/MarkEdit-theming).

<img width="344" title="DuoTone Light" src="https://github.com/user-attachments/assets/23fadf2a-701a-4b78-81c4-c182ecb231d5" /> <img width="344" title="DuoTone Dark" src="https://github.com/user-attachments/assets/b6a70da8-f8b7-4e96-801a-aecbfb82724b" />

For CSS customization, see MarkEdit's [Theming guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming). Keep personal overrides in `editor.css` instead of modifying the installed theme.

## Installation

Install from the [MarkEdit Extension Registry](https://markedit-app.github.io/extensions/#markedit-theme-duotone).

Fresh CSS installations select DuoTone for both appearances without restarting. When updating an enabled JavaScript installation to CSS, relaunch once to select its replacement automatically. Legacy theme-specific customizations are not transferred.

## Settings

The CSS theme works like a built-in theme: choose its light and dark palettes in **Settings**. Switching CSS themes does not require restarting.

The following configuration applies **only to the legacy JavaScript build**. In [settings.json](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#advanced-settings), its defaults are:

```json
{
  "extension.markeditThemeDuoTone": {
    "enabledMode": "both"
  }
}
```

- `enabledMode`: Enabled color scheme (`both`, `light`, `dark`, or `none` to disable).

For legacy color overrides, see the [MarkEdit-theming customization guide](https://github.com/MarkEdit-app/MarkEdit-theming/wiki#customization).

## Development

The [CSS stylesheet](dist/markedit-theme-duotone.css) is authored directly and needs no build step.

`yarn install && yarn build` rebuilds the **legacy JavaScript** locally in `dist`, preserving the CSS file. It does not install or copy either build into MarkEdit.

## Credits

The palettes and syntax colors are adapted from [@uiw/codemirror-theme-duotone](https://github.com/uiwjs/react-codemirror) v4.24.0, by Bram de Haan and based on [Simurai's DuoTone themes](https://simurai.com/projects/2016/01/01/duotone-themes). Editor controls use the palettes adapted to MarkEdit. Attribution and the MIT license are included in the stylesheet.
