# Herdr Glass

Glass is a dark, translucent theme and layout for [Herdr App](https://github.com/herdrdev/herdr-app). Window blur depends on your operating system and compositor.

![Herdr Glass theme preview](docs/ss.png)

## Install

Open Herdr once, then locate its configuration folder.

| Platform | Default folder |
| --- | --- |
| Linux and macOS | `~/.config/herdr-app/` |
| Windows | `%USERPROFILE%\.config\herdr-app\` |

If `HERDR_APP_HOME` is set, use that folder directly. Otherwise, if `XDG_CONFIG_HOME` is set, use its `herdr-app` subfolder.

Copy both `glass.json` files into their matching subfolders. Back up any existing copies first.

```text
herdr-app/
├── layouts/
│   └── glass.json
└── themes/
    └── glass.json
```

In Herdr, go to **Settings → Look → Other layouts** and select **Glass**.
