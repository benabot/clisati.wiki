[Accueil du Wiki](https://github.com/benabot/clisati/wiki/Accueil) · [Read in English](https://github.com/benabot/clisati/wiki/CLI-reference)

## Commandes

| Commande | Utilisation |
| --- | --- |
| `clisati` | Ouvre le menu interactif. |
| `clisati chapters` | Liste les identifiants, les titres traduits et le nombre total d’exercices par chapitre. |
| `clisati train [chapter-id]` | Démarre l’entraînement. Sans identifiant, ouvre le premier chapitre textuel éligible. |
| `clisati stats` | Affiche la progression active pour le niveau enregistré et les modules activés, ainsi que l’historique global. |
| `clisati prefs` | Affiche les préférences et les modules disponibles, ou modifie une préférence à la fois. |
| `clisati reset` | Demande la réinitialisation. Exige `--yes` et supprime le fichier de progression local reconnu. Voir [Réinitialiser la progression](https://github.com/benabot/clisati/wiki/Preferences-et-progression#r%C3%A9initialiser-la-progression). |
| `clisati help [command]` | Affiche l’aide. Chaque commande accepte aussi `-h` ou `--help`. |
| `clisati completion [shell]` | Affiche l’aide de génération des scripts d’autocomplétion. Indique `bash`, `zsh`, `fish` ou `powershell` pour afficher le script correspondant. La génération de script est distincte de la prise en charge d’un système par l’application. |
| `clisati --version` | Affiche la version et le SHA de compilation lorsqu’il est disponible. La forme courte est `-v`. |

## Options d’entraînement

- `--difficulty beginner`, `--difficulty intermediate` ou `--difficulty advanced` fixe le niveau de la séance. Sans cette option, le niveau enregistré s’applique.
- `--mode learn` est le mode par défaut. Utilise `--mode review` pour inclure les acquis dans une séance mélangée.
- `--all` parcourt le chapitre filtré en un seul lot, y compris les exercices acquis.

```sh
clisati train 00-premiers-pas --difficulty beginner
clisati train 00-premiers-pas --mode review --all
clisati train --help
```

Consulte les [modes d’entraînement](https://github.com/benabot/clisati/wiki/Entrainement) pour l’ordre des exercices et les actions au bilan.

## Préférences et fichier de progression

Utilise une seule option par appel à `prefs` parmi `--language en|fr`, `--difficulty beginner|intermediate|advanced`, `--enable MODULE` et `--disable MODULE`. Lance `clisati prefs` pour connaître les noms de modules.

```sh
clisati prefs --language fr
clisati prefs --enable fd
clisati --progress "$PWD/example-progress.json" stats
```

`--progress PATH` change le chemin du fichier JSON de progression pour cet appel. Utilise le même chemin pour l’entraînement et la consultation des statistiques correspondantes. Les préférences gardent leur propre fichier. Pour désactiver les couleurs, lance `NO_COLOR=1 clisati train`.
