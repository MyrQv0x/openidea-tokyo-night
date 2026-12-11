# Tokyo Night

An [OpenIDEA](https://github.com/l0ng-ai/openidea) plugin with three colour themes, a port of
[enkia's Tokyo Night](https://github.com/enkia/tokyo-night-vscode-theme) for VS Code. It is not an official release of
that theme.

| Theme             | Kind  | Editor background |
| ----------------- | ----- | ----------------- |
| Tokyo Night       | dark  | `#1a1b26`         |
| Tokyo Night Storm | dark  | `#24283b`         |
| Tokyo Night Light | light | `#e6e7ed`         |

## Use

Open **Settings › Plugins**, select Tokyo Night and press **Apply** next to a theme. **Use Default Theme** switches back.
Each theme also appears as a colour scheme in **Settings › Editor › Color Scheme**, so you can keep its syntax colours
under another UI theme.

The plugin is data only: no code, no permissions.

## How it differs from the VS Code theme

The colours come from the upstream `colors` and `tokenColors`, mapped to OpenIDEA's theme tokens as described in
`plugins/themes.md` of the OpenIDEA repository. A few things had to change:

- **Contrast.** Text and status colours are lifted just enough to reach 4.5:1 on OpenIDEA's surfaces (3:1 for soft
  syntax such as annotations). Upstream's dim UI greys were the main ones. Comments keep upstream's colour, which is
  2.5:1 in Night, 2.7:1 in Storm and 2.8:1 in Light on the editor background. The secondary, muted and subtle text
  colours are three steps of the editor foreground instead of upstream's greys.
- **Selection, hover and search matches.** Where upstream's colour is nearly the same as the surface behind it, a
  visible one is derived from the accent. This matters most in the Light theme, where upstream's list selection equals
  the editor background.
- **Light is light.** Upstream's Light file says `"type": "dark"`. Here `kind` is `light`.
- **Accent.** `--accent` is upstream's tab blue, lightened to 3:1 against the dark surfaces and 4.5:1 in Light.
- **Not ported.** Semantic token colours, file icons and workbench features OpenIDEA has no token for. Tokens that OpenIDEA adds after
  this plugin was written use the values of the built-in base theme.

The files in `themes/` are the source. They were generated from upstream with a script that is not part of this
repository; edit them directly.

## Check

```sh
openidea-plugin check   # validates the package as the IDE would install it
openidea-plugin link    # load this folder in the IDE, then Settings › Plugins
```

## Licence

MIT, see `LICENSE`. The colours are derived from Enkia's Tokyo Night, which is MIT licensed; its notice is in `NOTICE`.
The icon is original.
