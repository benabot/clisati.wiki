[Wiki home](https://github.com/benabot/clisati/wiki/Home) · [Lire en français](https://github.com/benabot/clisati/wiki/Compatibilite-et-FAQ)

## What was qualified for RC2?

| Area | Evidence and limits |
| --- | --- |
| Public archives | Native runs covered macOS and Linux on ARM64 and AMD64. Installation from public downloads and a first offline session were additionally exercised on macOS ARM64 and Debian ARM64. |
| Homebrew candidate cask | Native public install, first session and removal were exercised on all four targets, including macOS 15.8.3 Intel and Ubuntu 24.04.5 AMD64. A cask upgrade awaits the next candidate publication. |
| Standalone Debian packages | Native package lifecycle on Ubuntu 24.04 for both architectures, plus install, reinstall and removal of the public package on Debian 13.8 ARM64. |
| Go and sources | The tagged Go module was installed and exercised on macOS and Debian ARM64. The tag was also built and exercised from source on macOS ARM64. |
| macOS Installer | The private RC2 package was tested on a clean ARM64 VM startup disk and on isolated APFS on Intel. The clean Intel startup-disk flow, coexistence with Intel or Rosetta Homebrew under `/usr/local`, and translated execution under Rosetta were outside the completed qualification. The binaries declare macOS 13 as their deployment target. A Ventura install and launch were not exercised. |

BSD targets are experimental. Windows is outside the initial distribution scope. Individual terminal, OS, CPU and filesystem combinations may differ from the qualified environments. See the [P5 compatibility matrix](https://github.com/benabot/clisati/blob/ec74ba48b5cb5bd99b607452a622bb556a6cfc38/docs/COMPATIBILITY.md) and [public RC2 qualification](https://github.com/benabot/clisati/blob/ec74ba48b5cb5bd99b607452a622bb556a6cfc38/docs/RELEASE.md#qualification-publique-rc2).

## The menu will not open

The menu needs a compatible terminal attached for both input and output. If input or output is redirected, or the terminal reports `TERM=dumb`, use `clisati train` for text exercises. To disable colors, use `NO_COLOR=1 clisati` or `NO_COLOR=1 clisati train`. In the menu this changes styling while preserving the control sequences required to draw the interface.

## A key is missing or rejected

Check the shell and editing mode named in the exercise. Your terminal, multiplexer or keyboard settings can intercept keys or translate Alt/Meta/Option sequences. Try the gesture with the exercise’s stated context in a compatible terminal. If the gesture cannot be captured, choose one of the text exercises. A PTY test can show what Clisati does with particular bytes, while a physical test verifies what a given setup actually sends.

## A chapter or exercise is unavailable

Check the difficulty and enabled modules with `clisati prefs`. Some exercises use several modules together. An acquired exercise is excluded from a short Learn batch. Use Review or the full chapter to include it. See [training](https://github.com/benabot/clisati/wiki/Training) and [preferences](https://github.com/benabot/clisati/wiki/Preferences-and-progress).

## The executable will not start, or the checksum differs

Confirm that the file is for your OS and CPU. Compare its SHA-256 with the exact filename in the RC2 manifest. If the hash differs, discard that download and get a new copy from GitHub Releases. If macOS still blocks it after verification, capture the exact message and report the installation route. See [installation](https://github.com/benabot/clisati/wiki/Installation) and [contributing](https://github.com/benabot/clisati/wiki/Contributing).

## Clisati cannot save my results

Check that the selected local directory is writable and that a custom `--progress` path points to the intended file. Use one writer per file and keep a copy of the existing data before investigating storage errors. Linux needs filesystem support for publishing a new file without overwriting an existing one (`renameat2` with `RENAME_NOREPLACE`). Read the diagnostic and check the [data directory rules](https://github.com/benabot/clisati/wiki/Preferences-and-progress).

## Do I need the internet, Bash, Zsh or the optional tools?

After installation, training and progress work offline. Command and shortcut topics name the relevant shell or tool for the lesson. The prebuilt application runs without a specific shell or the tools it teaches. Clisati checks typed responses locally and stores preferences and progress on your device.
