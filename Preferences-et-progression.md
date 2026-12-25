[Accueil du Wiki](https://github.com/benabot/clisati/wiki/Accueil) · [Read in English](https://github.com/benabot/clisati/wiki/Preferences-and-progress)

## Enregistrer les préférences

Depuis l’accueil, ouvre **Préférences**. Sélectionne la langue, le niveau par défaut ou un module CLI et appuie sur Entrée pour le modifier. Appuie sur `s` pour enregistrer ou sur Échap pour quitter sans enregistrer les changements en attente. L’anglais et le niveau Débutant sont les réglages initiaux. Le module Git est activé au départ et les modules optionnels s’activent individuellement.

```sh
clisati prefs
clisati prefs --language fr
clisati prefs --difficulty intermediate
clisati prefs --enable fd
clisati prefs --disable fd
```

La CLI accepte une modification par appel. L’activation d’un module rend ses exercices accessibles lorsque les autres filtres le permettent. Clisati utilise le corpus intégré même si l’outil correspondant est absent.

![Écran des préférences avec la langue, le niveau et les modules CLI](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-preferences.webp)

## Consulter la progression et en garder une copie

**Ma progression** et `clisati stats` affichent les acquis actifs pour le niveau et les modules configurés, ainsi que l’historique global. Les deux langues partagent la même progression. Désactiver un module change les compteurs actifs et conserve les résultats passés dans l’historique.

Clisati conserve deux fichiers locaux distincts, `preferences.json` et `progress.json`, dans `$XDG_DATA_HOME/clisati` lorsque `XDG_DATA_HOME` est un chemin absolu. À défaut, il utilise `$HOME/.local/share/clisati`. Si seul l’ancien répertoire `cli-drill` existe sous cette base, Clisati l’utilise sur place. Si les deux existent, les historiques restent distincts et Clisati utilise `clisati`. Ferme Clisati et copie les fichiers du répertoire réellement utilisé si tu veux en garder une sauvegarde. Utilise un seul processus écrivain par fichier.

![Écran de progression avec les acquis actifs et l’historique global](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-progress.webp)

[Voir la réponse, l’explication et la progression (GIF, 1,72 Mo)](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-learning-progress-short.gif)

## Réinitialiser la progression

`clisati reset --yes` supprime le fichier de progression JSON v1 reconnu. Si le fichier est absent, la progression est déjà réinitialisée. Sauvegarde le fichier au préalable pour conserver les résultats. Si tu utilises un chemin personnalisé avec `--progress`, vérifie le fichier visé avant de confirmer. Les préférences sont stockées à part. La réinitialisation refuse les liens symboliques, les fichiers avec plusieurs liens physiques et les fichiers dont le format de progression n’est pas reconnu.
