# BetterCheatCommandManagement tweaked

A cheat command managing mod for **Degrees of Lewdity**, loaded by DOL ModLoader.

This repository is maintained as a fork of the abandoned upstream project
(`Tony70124/BetterCheatCommandManagement-for-DOL`).
Original mod by **TonyCheung**.

## Compatibility

- Degrees of Lewdity: `0.5.13.8`
- ModLoader: `2.101.1`
- Required built-in addons: `TweeReplacer`, `ReplacePatcher`

## Changes

### 2.1.5

- Fixed the `StoryCaption` ReplacePatcher target for DoL 0.5.13.8.
- `$options.tipdisable` changed from the string value `"f"` to a boolean,
  so the old anchor no longer existed and ReplacePatcher reported:
  `cannot find 'from': <<if $options.tipdisable is "f" and ...>>`.
- Updated both the match string and the reinserted original condition to:
  `<<if !$options.tipdisable and (!$statFreeze or $hc)>>`.

## Installation

Pack the repository contents into a ModLoader zip with `boot.json` at the zip
root, or download a release artifact if one is available.

The mod adds:

- 场景建造
- 言灵设置

to the game sidebar and integrates with the cheat command manager.

## Notes

The repository previously contained only release zip files. The source files
are now kept unpacked so the patch can be reviewed and maintained.
