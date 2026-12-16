[Wiki home](https://github.com/benabot/clisati/wiki/Home) · [Lire en français](https://github.com/benabot/clisati/wiki/Installation-FR)

## Requirements

Choose macOS or Linux and the archive or package for your CPU. `uname -m` reports `arm64` or `aarch64` on ARM64 and `x86_64` on AMD64 (Intel Macs and x86-64 Linux systems). On a Mac running a translated shell, check the Mac’s processor in About This Mac.

Keep a writable local data directory. The menu and live key capture require a compatible terminal with terminal input and output. Prebuilt binaries need neither Go nor the tools taught in the exercises. See [Compatibility](https://github.com/benabot/clisati/wiki/Compatibility-and-FAQ).

## Public v1.0.0-rc.2 channels

### Homebrew

With Homebrew set up, install from the [candidate tap](https://github.com/benabot/homebrew-clisati-rc). If Homebrew requests trust, review the tap and use the prompt’s command for this specific cask.

```sh
brew install --cask benabot/clisati-rc/clisati-rc
clisati --version
```

### Archives for macOS and Linux

Download from the [RC2 release](https://github.com/benabot/clisati/releases/tag/v1.0.0-rc.2). The macOS executables in these archives are signed and notarized.

| System | ARM64 | AMD64 |
| --- | --- | --- |
| macOS | [Apple silicon](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_v1.0.0-rc.2_darwin_arm64.tar.gz) | [Intel](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_v1.0.0-rc.2_darwin_amd64.tar.gz) |
| Linux | [ARM64](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_v1.0.0-rc.2_linux_arm64.tar.gz) | [AMD64](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_v1.0.0-rc.2_linux_amd64.tar.gz) |

Download [checksums.txt](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/checksums.txt). In the download directory, compute the SHA-256 and compare it with the line for your exact filename. This example uses Apple silicon. On Linux, use `sha256sum` and the Linux filename.

```sh
shasum -a 256 clisati_v1.0.0-rc.2_darwin_arm64.tar.gz
```

Once the values match, extract and check the executable.

```sh
tar -xzf clisati_v1.0.0-rc.2_darwin_arm64.tar.gz
./clisati --version
```

Use your selected archive name when extracting. Run `./clisati` from the directory containing the executable, or place the executable in a directory on your `PATH`.

### Local Debian packages

For Debian or Ubuntu, download the [ARM64 .deb](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_1.0.0-rc.2_arm64.deb) or [AMD64 .deb](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_1.0.0-rc.2_amd64.deb) from GitHub Releases. Verify its SHA-256 against [checksums.txt](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/checksums.txt). APT takes a local path. For example, on ARM64, run the following from the download directory.

```sh
sudo apt install ./clisati_1.0.0-rc.2_arm64.deb
clisati --version
```

Use the downloaded filename on AMD64. APT reports the package version as `1.0.0~rc.2`, while the executable reports `v1.0.0-rc.2`.

### Go installation or build from source

Use Go 1.26.0 or later, preferably a current patch of a supported release. Add your Go binary directory to `PATH` for `go install`.

```sh
go install github.com/benabot/clisati/cmd/clisati@v1.0.0-rc.2
clisati --version
```

Go module installation can report `SHA unknown` while still reporting the correct version. For a build from a checkout, use Git and the exact RC2 tag. The first build may download dependencies.

```sh
git clone --branch v1.0.0-rc.2 --single-branch https://github.com/benabot/clisati.git
cd clisati
go build -mod=readonly -o clisati ./cmd/clisati
./clisati --version
```

A direct build reports `dev` and the Git SHA when available.

## Channels planned for stable v1.0.0

A signed and notarized macOS Installer package for Apple silicon and Intel is planned after qualification of the exact stable package. The RC2 Installer package was private qualification material. The separate stable Homebrew channel will use `benabot/tap` after publication. Stable archives, standalone Debian packages, the versioned Go module and source are also planned. Check [GitHub Releases](https://github.com/benabot/clisati/releases) for availability before using the stable channels.

Next, [start a first session](https://github.com/benabot/clisati/wiki/First-steps).
