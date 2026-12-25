[Accueil du Wiki](https://github.com/benabot/clisati/wiki/Accueil) · [Read in English](https://github.com/benabot/clisati/wiki/First-steps)

## Démarrer depuis le menu

1. Pour passer l’interface en français, lance `clisati prefs --language fr` (ou `./clisati prefs --language fr` depuis le répertoire de l’exécutable). Lance ensuite `clisati`, ou `./clisati` si l’exécutable est dans le répertoire courant.
2. Sélectionne **Commencer** avec les flèches et appuie sur Entrée. Le parcours par défaut ouvre un exercice textuel du premier chapitre éligible.
3. Saisis ta réponse dans l’invite de Clisati. Par exemple, si l’exercice demande la commande qui affiche le répertoire courant, écris `pwd` **comme réponse**. Clisati vérifie la saisie selon l’exercice, sans l’exécuter.
4. Lis la correction et l’explication, puis appuie sur Entrée pour continuer. En fin de lot, suis les actions affichées. Depuis l’accueil, ouvre **Ma progression** pour consulter tes résultats.
5. Pour choisir un autre sujet, utilise **Parcourir les chapitres**. Pour pratiquer des appuis réels, ouvre **Raccourcis clavier** dans un terminal compatible.

![Accueil de Clisati avec l’action Commencer sélectionnée](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-home.webp)

![Correction et explication affichées par Clisati après une réponse](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-corrected-exercise.webp)

[Voir une première séance (GIF, 1,79 Mo)](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-demo.gif)

Utilise `h` pour l’aide du menu, Échap pour revenir en arrière et PgUp/PgDn pour parcourir les contenus longs. Dans un exercice, suis les indications affichées.

## Utiliser le mode textuel

Si le menu est indisponible, le parcours textuel permet de répondre aux exercices.

```sh
clisati chapters
clisati train
clisati stats
```

Pour choisir un sujet ou changer de langue, consulte les [parcours pédagogiques](https://github.com/benabot/clisati/wiki/Parcours-pedagogiques) et les [préférences](https://github.com/benabot/clisati/wiki/Preferences-et-progression).
