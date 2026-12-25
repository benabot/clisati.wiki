[Wiki home](https://github.com/benabot/clisati/wiki/Home) · [Lire en français](https://github.com/benabot/clisati/wiki/Preferences-et-progression)

## Save preferences

Choose **Preferences** from the home menu. Highlight the language, default difficulty or a CLI module and use Enter to change it. Press `s` to save or Esc to leave without saving pending changes. English and Beginner are the initial defaults. The Git module starts enabled, and the optional modules can be enabled individually.

```sh
clisati prefs
clisati prefs --language en
clisati prefs --difficulty intermediate
clisati prefs --enable fd
clisati prefs --disable fd
```

The CLI accepts one change per call. Enabling a module unlocks matching exercises once their other filters are satisfied. Clisati works with its built-in corpus even if the corresponding tool is absent.

![Preferences screen with language, difficulty and CLI modules](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-preferences.webp)

## Read progress and keep a copy

**My progress** and `clisati stats` show active acquired exercises for your configured difficulty and modules, plus overall history. Changing language keeps the same progress. Disabling a module changes the active counts and keeps past results in history.

Clisati keeps separate local files, `preferences.json` and `progress.json`, in `$XDG_DATA_HOME/clisati` when `XDG_DATA_HOME` is absolute. Otherwise it uses `$HOME/.local/share/clisati`. If only the legacy `cli-drill` directory exists under that base, Clisati uses it in place. If both directories exist, their histories stay separate and Clisati uses `clisati`. With Clisati closed, copy the files from the actual data directory if you need a backup. Use one writing process per file.

![Progress screen with active progress and overall history](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-progress.webp)

[Watch answers, explanations and progress (GIF, 1.72 MB)](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-learning-progress-short.gif)

## Resetting progress

`clisati reset --yes` deletes the recognized JSON v1 progress file. A missing file is already reset. Back up the file first if you want to keep those results. If you set a custom `--progress` path, check the selected file before confirming. Preferences are stored separately. Reset refuses symbolic links, files with multiple hard links and files it cannot recognize as supported progress.
