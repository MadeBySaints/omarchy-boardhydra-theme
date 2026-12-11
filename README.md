# BoardHydra theme for Omarchy

A violet-black theme with blue, teal, green and gold accents for [Omarchy](https://omarchy.org/), based on [BoardHydra](https://boardhydra.com), with hydra and kanban-board wallpapers.

![Preview](preview.png)

## Screenshots

| Hydra wallpaper | Board wallpaper with BoardHydra Desk |
| --- | --- |
| ![BoardHydra hydra wallpaper with blue, teal and green heads on a violet-black desktop](screenshots/hydra-desktop.png) | ![BoardHydra Desk displaying sample cards in the Holo style over the board wallpaper](screenshots/board-desktop.png) |

The live cards, search, filters and Holo styling in the board screenshot come from the optional [BoardHydra Desk plugin](https://github.com/MadeBySaints/omarchy-boardhydra-desk). The theme supplies the wallpaper and desktop palette.

## Install

```bash
omarchy theme install boardhydra
```

It is also listed on [themes.omarchy.org](https://themes.omarchy.org). To install straight from this repository instead:

```bash
omarchy theme install https://github.com/MadeBySaints/omarchy-boardhydra-theme.git
```

The theme installs as `boardhydra` and is applied right away. You can switch back to it later with `omarchy theme set boardhydra`.

## Update

```bash
omarchy theme update
```

## Wallpapers

- `1-hydra.webp`: the BoardHydra hydra (lossless, so the same pixels as the original PNG at a fraction of the size)
- `2-board.png`: a kanban board with painted columns. It is meant to be used with the [BoardHydra Desk](https://github.com/MadeBySaints/omarchy-boardhydra-desk) shell plugin, which draws live cards on top of it.

Use `omarchy theme bg next` to cycle between them.

## Remove

```bash
omarchy theme remove boardhydra
```

## License

The config files (`colors.toml`) and this README are MIT licensed. The wallpapers, screenshots and preview are © madebysaints, all rights reserved: you can use them as part of this theme but not reuse or modify them elsewhere. See [LICENSE](LICENSE) for details.
