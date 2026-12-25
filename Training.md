[Wiki home](https://github.com/benabot/clisati/wiki/Home) · [Lire en français](https://github.com/benabot/clisati/wiki/Entrainement)

## Choose a mode and format

In the chapter details, use `d` for difficulty, `m` for mode and `a` for format. In the CLI, the corresponding options are `--difficulty`, `--mode` and `--all`.

| Choice | What happens |
| --- | --- |
| Learn, short batches | Practise exercises you have yet to acquire, in chapter order for guided chapters and shuffled for independent chapters. |
| Review, short batches | Practise all eligible exercises in shuffled order, including ones you have acquired. |
| Full chapter (`--all`) | Work through all eligible exercises in a single batch, including acquired ones. Learn keeps guided order where applicable. Review shuffles. |

Short batches contain up to six exercises. In the summary, press `c` to take the next batch from the visit, `r` to revisit mistakes from the batch or `q` to finish, when the action is offered. Continuing picks up exercises that have yet to be presented during that visit.

## Answer an exercise

- **Command simulation.** Enter the expected command in Clisati. It checks your answer as text.
- **Scenario.** Read the simulated context and respond to the specific task or diagnosis in the prompt.
- **Free answer.** Type a short answer in the form requested.
- **Multiple choice.** Select from the options shown. In the text CLI, enter the displayed option number.
- **Live key capture.** In **Keyboard shortcuts**, read the prompt and press the requested keys in the capture step. Capture checks what the terminal sends. The exercise describes what the key would do in the shell or editor.

![A multiple-choice exercise asks about moving one screen in less](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-quiz.webp)

![Clisati displays the result of live key capture](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-shortcut.webp)

[Watch live key capture (GIF, 0.77 MB)](https://raw.githubusercontent.com/benabot/clisati/9b5fb7cfafdea9b4cefae1eee15b5dd12de51695/docs/assets/demo/signature/clisati-keyboard-shortcuts.gif)

If a key is intercepted or sends an unsupported sequence, use the [compatibility guide](https://github.com/benabot/clisati/wiki/Compatibility-and-FAQ) or choose a text chapter. See the [CLI reference](https://github.com/benabot/clisati/wiki/CLI-reference) for session examples.
