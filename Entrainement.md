[Accueil du Wiki](https://github.com/benabot/clisati/wiki/Accueil) · [Read in English](https://github.com/benabot/clisati/wiki/Training)

## Choisir un mode et un format

Dans le détail d’un chapitre, utilise `d` pour le niveau, `m` pour le mode et `a` pour le format. En CLI, les options correspondantes sont `--difficulty`, `--mode` et `--all`.

| Choix | Déroulement |
| --- | --- |
| Apprendre, lots courts | Entraîne-toi sur les exercices non acquis, dans l’ordre des chapitres guidés ou dans un ordre aléatoire pour les chapitres indépendants. |
| Réviser, lots courts | Entraîne-toi sur tous les exercices éligibles dans un ordre aléatoire, y compris les exercices acquis. |
| Chapitre intégral (`--all`) | Traite tous les exercices éligibles en un lot, y compris les acquis. Apprendre suit l’ordre des chapitres guidés. Réviser mélange les exercices. |

Un lot court contient jusqu’à six exercices. Au bilan, si l’action est proposée, utilise `c` pour ouvrir le lot suivant de la visite, `r` pour revoir les erreurs du lot ou `q` pour terminer. Continuer reprend avec les exercices encore jamais présentés pendant cette visite.

## Répondre aux exercices

- **Commande simulée.** Écris la commande attendue dans Clisati, qui vérifie la réponse comme du texte.
- **Scénario.** Lis le contexte simulé, puis réponds à la tâche ou au diagnostic demandé dans l’énoncé.
- **Réponse libre.** Saisis une réponse courte dans la forme demandée.
- **QCM.** Sélectionne une proposition parmi celles affichées. Dans la CLI textuelle, saisis le numéro indiqué.
- **Capture réelle des touches.** Dans **Raccourcis clavier**, lis l’énoncé puis presse les touches demandées à l’étape de capture. Clisati vérifie ce que transmet le terminal. L’exercice explique l’effet de la touche dans le shell ou l’éditeur.

![Un QCM demande comment avancer d’un écran dans less](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-quiz.webp)

![Clisati affiche le résultat de la capture d’un raccourci](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-shortcut.webp)

[Voir une capture réelle (GIF, 0,77 Mo)](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-keyboard-shortcuts.gif)

Si une touche est interceptée ou envoie une séquence non prise en charge, consulte le [guide de compatibilité](https://github.com/benabot/clisati/wiki/Compatibilite-et-FAQ) ou choisis un chapitre textuel. La [référence CLI](https://github.com/benabot/clisati/wiki/Reference-CLI) donne des exemples de séances.
