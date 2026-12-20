# Yoski's Toolkit (Geode mod)

## Get the .geode file (no local setup)

1. Create a new GitHub repo and upload everything in this folder, including the hidden `.github` folder.
2. Open the repo's **Actions** tab. The "Build Mod" workflow runs on every push, or you can run it by hand.
3. When it finishes (about 5 to 10 minutes), open the run and download the `yoski-toolkit-windows` artifact. Unzip it to get `yoski.toolkit.geode`.
4. Put `yoski.toolkit.geode` in `Geometry Dash\geode\mods\`, or install it from the Geode menu in-game.

## Build locally instead

Install the Geode CLI and SDK (see docs.geode-sdk.org), then run `geode build` in this folder.

## Notes

- Targets Geode v5 and GD 2.2081.
- Start pos keybinds are set in the mod's settings page.
