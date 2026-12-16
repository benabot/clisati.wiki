[Accueil du Wiki](https://github.com/benabot/clisati/wiki/Accueil) · [Read in English](https://github.com/benabot/clisati/wiki/Compatibility-and-FAQ)

## Qu’a-t-on qualifié avec la RC2 ?

| Domaine | Preuves et limites |
| --- | --- |
| Archives publiques | Exécutions natives sur macOS et Linux en ARM64 et AMD64. L’installation depuis les archives publiques et la première séance hors ligne ont aussi été exercées sur macOS ARM64 et Debian ARM64. |
| Cask Homebrew candidat | Installation publique native, première séance et retrait sur les quatre cibles, dont macOS 15.8.3 Intel et Ubuntu 24.04.5 AMD64. La mise à niveau du cask reste à vérifier lors de la prochaine publication du canal. |
| Paquets Debian autonomes | Cycle natif sous Ubuntu 24.04 sur les deux architectures, ainsi qu’installation, réinstallation et retrait du paquet public sous Debian 13.8 ARM64. |
| Go et sources | Le module Go au tag a été installé et exercé sur macOS et Debian ARM64. La compilation et l’utilisation depuis les sources du tag ont aussi été vérifiées sur macOS ARM64. |
| Installateur macOS | Le paquet privé RC2 a été testé en VM depuis un démarrage propre ARM64 et sur volume APFS isolé sur Intel. Le démarrage propre Intel, la coexistence Homebrew Intel ou Rosetta sous `/usr/local` et l’exécution traduite sous Rosetta restent hors de la qualification effectuée. Les binaires déclarent macOS 13 comme cible de déploiement. L’installation et le lancement sous Ventura restent à vérifier. |

Les cibles BSD restent expérimentales. Windows est hors du périmètre initial de distribution. Les combinaisons de terminaux, systèmes, processeurs et volumes peuvent différer des environnements qualifiés. Voir la [matrice de compatibilité P5](https://github.com/benabot/clisati/blob/ec74ba48b5cb5bd99b607452a622bb556a6cfc38/docs/COMPATIBILITY.md) et la [qualification publique de la RC2](https://github.com/benabot/clisati/blob/ec74ba48b5cb5bd99b607452a622bb556a6cfc38/docs/RELEASE.md#qualification-publique-rc2).

## Le menu ne s’ouvre pas

Le menu demande un terminal compatible en entrée et en sortie. Si un flux est redirigé ou si le terminal annonce `TERM=dumb`, utilise `clisati train` pour faire des exercices textuels. Pour désactiver les couleurs, lance `NO_COLOR=1 clisati` ou `NO_COLOR=1 clisati train`. Dans le menu, ce réglage change le style tout en conservant les séquences de contrôle nécessaires à son affichage.

## Une touche est ignorée ou refusée

Vérifie le shell et le mode d’édition mentionnés dans l’exercice. Le terminal, le multiplexeur ou les réglages clavier peuvent intercepter une touche ou transformer les séquences Alt, Meta ou Option. Essaie le geste dans le contexte indiqué par l’énoncé et dans un terminal compatible. Si le geste ne peut pas être capturé, choisis un exercice textuel. Un test PTY montre la réaction de Clisati à des octets précis, tandis qu’un essai physique vérifie ce que transmet un environnement donné.

## Un chapitre ou un exercice est indisponible

Vérifie le niveau et les modules activés avec `clisati prefs`. Certains exercices demandent plusieurs modules à la fois. Un acquis est exclu d’un lot court en mode Apprendre. Choisis Réviser ou le chapitre intégral pour l’inclure. Voir les [modes d’entraînement](https://github.com/benabot/clisati/wiki/Entrainement) et les [préférences](https://github.com/benabot/clisati/wiki/Preferences-et-progression).

## L’exécutable ne démarre pas ou l’empreinte diffère

Vérifie le système et le processeur visés par le fichier. Compare son SHA-256 à l’empreinte du nom exact dans le manifeste RC2. Si l’empreinte diffère, écarte ce téléchargement et récupère une nouvelle copie depuis GitHub Releases. Si macOS bloque encore le lancement après vérification, relève le message exact et signale le canal d’installation. Voir [Installation](https://github.com/benabot/clisati/wiki/Installation-FR) et [Contribution](https://github.com/benabot/clisati/wiki/Contribution).

## Clisati ne peut pas enregistrer mes résultats

Vérifie que le répertoire local choisi est accessible en écriture et que `--progress`, si tu l’utilises, cible le fichier voulu. Utilise un seul processus écrivain par fichier et garde une copie des données existantes avant d’examiner l’erreur. Sous Linux, le système de fichiers doit pouvoir publier un nouveau fichier sans écraser un fichier existant (`renameat2` avec `RENAME_NOREPLACE`). Lis le diagnostic et consulte les [règles du répertoire de données](https://github.com/benabot/clisati/wiki/Preferences-et-progression).

## Faut-il Internet, Bash, Zsh ou les outils optionnels ?

Après installation, l’entraînement et la progression fonctionnent hors ligne. Les exercices précisent le shell ou l’outil concerné par la leçon. L’application précompilée fonctionne sans shell particulier et sans les outils abordés. Clisati vérifie les réponses localement et conserve tes préférences et ta progression sur ton appareil.
