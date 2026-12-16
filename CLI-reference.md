[Wiki home](https://github.com/benabot/clisati/wiki/Home) · [Lire en français](https://github.com/benabot/clisati/wiki/Reference-CLI)

## Commands

| Command | Use |
| --- | --- |
| `clisati` | Open the interactive menu. |
| `clisati chapters` | List chapter IDs, localized titles and total exercise counts. |
| `clisati train [chapter-id]` | Start training. Without an ID, select the first eligible text chapter. |
| `clisati stats` | Show active progress for the saved level and enabled modules, alongside overall history. |
| `clisati prefs` | Show the saved preferences and available modules, or change one preference at a time. |
| `clisati reset` | Request a progress reset. Requires `--yes` and deletes the recognized local progress file. See [Resetting progress](https://github.com/benabot/clisati/wiki/Preferences-and-progress#resetting-progress). |
| `clisati help [command]` | Show help. Each command also has `-h` or `--help`. |
| `clisati completion [shell]` | Help for generating completion scripts. Use `bash`, `zsh`, `fish` or `powershell` to print the corresponding script. Script generation is separate from application platform support. |
| `clisati --version` | Show the version and build SHA when available. Short form `-v`. |

## Training options

- `--difficulty beginner`, `--difficulty intermediate` or `--difficulty advanced` selects a level for this session. With no override, the saved default applies.
- `--mode learn` is the default. Use `--mode review` to include acquired exercises in a shuffled session.
- `--all` runs the full filtered chapter in one batch, including acquired exercises.

```sh
clisati train 00-premiers-pas --difficulty beginner
clisati train 00-premiers-pas --mode review --all
clisati train --help
```

See [training modes](https://github.com/benabot/clisati/wiki/Training) for session order and summary actions.

## Preferences and file overrides

Use one of `prefs --language en|fr`, `prefs --difficulty beginner|intermediate|advanced`, `prefs --enable MODULE` or `prefs --disable MODULE` per invocation. Run `clisati prefs` for the module names.

```sh
clisati prefs --language en
clisati prefs --enable fd
clisati --progress "$PWD/example-progress.json" stats
```

`--progress PATH` overrides the progress JSON path for that invocation. Use the same path for training and viewing its statistics. Preferences keep their own file. For a terminal without colors, use `NO_COLOR=1 clisati train`.
