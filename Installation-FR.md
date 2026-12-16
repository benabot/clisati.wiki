[Accueil du Wiki](https://github.com/benabot/clisati/wiki/Accueil) · [Read in English](https://github.com/benabot/clisati/wiki/Installation)

## Prérequis

Choisis macOS ou Linux et le fichier adapté à ton processeur. `uname -m` indique `arm64` ou `aarch64` sur ARM64 et `x86_64` sur AMD64 (Mac Intel et Linux x86-64). Si le shell du Mac s’exécute sous traduction, vérifie le processeur dans À propos de ce Mac.

Prévois un répertoire local accessible en écriture. Le menu et la capture des touches exigent un terminal compatible en entrée et en sortie. Les exécutables précompilés fonctionnent sans Go et sans les outils abordés dans les exercices. Voir [Compatibilité](https://github.com/benabot/clisati/wiki/Compatibilite-et-FAQ).

## Canaux publics de v1.0.0-rc.2

### Homebrew

Si Homebrew est configuré, installe Clisati depuis le [tap candidat](https://github.com/benabot/homebrew-clisati-rc). Si Homebrew te demande d’accorder ta confiance au tap, examine-le et utilise la commande proposée pour ce cask précis.

```sh
brew install --cask benabot/clisati-rc/clisati-rc
clisati --version
```

### Archives macOS et Linux

Télécharge l’archive depuis la [publication RC2](https://github.com/benabot/clisati/releases/tag/v1.0.0-rc.2). Les exécutables macOS de ces archives sont signés et notarisés.

| Système | ARM64 | AMD64 |
| --- | --- | --- |
| macOS | [Puce Apple](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_v1.0.0-rc.2_darwin_arm64.tar.gz) | [Intel](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_v1.0.0-rc.2_darwin_amd64.tar.gz) |
| Linux | [ARM64](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_v1.0.0-rc.2_linux_arm64.tar.gz) | [AMD64](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_v1.0.0-rc.2_linux_amd64.tar.gz) |

Télécharge [checksums.txt](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/checksums.txt). Depuis le répertoire de téléchargement, calcule le SHA-256 et compare-le à la ligne du fichier exact. Cet exemple utilise un Mac à puce Apple. Sous Linux, utilise `sha256sum` avec le nom de l’archive Linux.

```sh
shasum -a 256 clisati_v1.0.0-rc.2_darwin_arm64.tar.gz
```

Une fois l’empreinte vérifiée, extrais et contrôle l’exécutable.

```sh
tar -xzf clisati_v1.0.0-rc.2_darwin_arm64.tar.gz
./clisati --version
```

Adapte le nom d’archive au fichier choisi. Lance `./clisati` depuis le répertoire de l’exécutable, ou place cet exécutable dans un répertoire de ton `PATH`.

### Paquets Debian locaux

Sous Debian ou Ubuntu, télécharge le [.deb ARM64](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_1.0.0-rc.2_arm64.deb) ou le [.deb AMD64](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/clisati_1.0.0-rc.2_amd64.deb) depuis GitHub Releases. Vérifie son empreinte SHA-256 avec [checksums.txt](https://github.com/benabot/clisati/releases/download/v1.0.0-rc.2/checksums.txt). APT reçoit le chemin du fichier local. Par exemple, sur ARM64, lance ces commandes depuis le répertoire de téléchargement.

```sh
sudo apt install ./clisati_1.0.0-rc.2_arm64.deb
clisati --version
```

Sur AMD64, utilise le nom du fichier correspondant. APT affiche la version du paquet `1.0.0~rc.2`, tandis que l’exécutable affiche `v1.0.0-rc.2`.

### Installation Go ou compilation depuis les sources

Utilise Go 1.26.0 ou ultérieur, de préférence avec un correctif maintenu. Pour `go install`, ajoute le répertoire des exécutables Go à ton `PATH`.

```sh
go install github.com/benabot/clisati/cmd/clisati@v1.0.0-rc.2
clisati --version
```

L’installation via le module Go peut afficher `SHA unknown` tout en indiquant la bonne version. Pour compiler depuis un checkout, utilise Git et le tag exact de la RC2. La première compilation peut télécharger des dépendances.

```sh
git clone --branch v1.0.0-rc.2 --single-branch https://github.com/benabot/clisati.git
cd clisati
go build -mod=readonly -o clisati ./cmd/clisati
./clisati --version
```

Une compilation directe affiche `dev` et le SHA Git lorsqu’il est disponible.

## Canaux prévus pour la stable v1.0.0

Un installateur macOS signé et notarisé pour Mac à puce Apple et Intel est prévu après qualification du paquet stable exact. L’installateur RC2 était réservé à la qualification privée. Le canal Homebrew stable séparé utilisera `benabot/tap` après publication. Les archives, les paquets Debian autonomes, le module Go versionné et les sources sont également prévus. Vérifie leur disponibilité dans [GitHub Releases](https://github.com/benabot/clisati/releases) avant d’utiliser les canaux stables.

Ensuite, [lance une première séance](https://github.com/benabot/clisati/wiki/Premiers-pas).
