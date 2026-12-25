**English** | [Türkçe](README.tr.md)

# Unsigned

**How an AI picks its words, slowed down until you can see it.**

### [▶ Play it in your browser](https://mehmetemreak.github.io/unsigned/)

![A sentence writes itself along a curve. The words it didn't choose stay beside it in pale ink. A red spark lands on one of them, and the sentence changes.](assets/preview.gif)

Press the red dot and a voice starts talking. Every time it could have said something else, you see the words it didn't pick. Touch one, and it says that instead.

It takes under two minutes and it has sound. Stay to the end. There is a [Turkish version](https://mehmetemreak.github.io/unsigned/#tr) too, written for Turkish and not translated: there, some choices fall inside a word.

## What is an LLM?

LLM stands for **large language model**. It is the kind of program behind chatbots such as Claude and ChatGPT, and it writes like this:

1. It looks at the text so far.
2. It gives odds to everything that could come next.
3. It picks one and adds it to the text.
4. It goes back to step 1.

It learned those odds from an enormous amount of writing by people. *Unsigned* shows you steps 2 and 3, the part that normally goes by too fast to notice.

## What is true and what is staged

This is a demonstration, not a real model. Nothing here is computed by an AI while you watch.

| | In *Unsigned* | In a real LLM |
|---|---|---|
| **Where the words come from** | Written in advance, with the alternatives left in | Worked out by the model at every step |
| **Options at each turn** | Two to six | Tens of thousands or more ([50,257 in GPT-2](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf), [256,000 in Gemma 2B](https://arxiv.org/abs/2512.22682)) |
| **Size of each piece** | A word or a phrase | A [token](https://arxiv.org/abs/2301.10226), which is a word or part of one |
| **The odds** | All equal | Very uneven |
| **What sets the odds** | Nothing, it's a dice roll | All the text that came before |

What it does get right is the shape of the thing: one piece at a time, each choice closing off the others, and a small change early on leading somewhere else.

In English there are 63 turning points, which makes 278,803,926,052,582,229,674,945,413,120 possible versions. You will almost certainly be the only person to see yours.

## Things to try

- **Leave it alone.** Watch where chance takes it.
- **Rest your cursor on a pale word.** The voice waits while you decide.
- **Touch one early.** Everything after it is rolled again.
- **Look at the end.** The words you chose are in red.
- **Click the final picture** to go back in and read it up close.
- **Press "what just happened?"** for the short explanation.

## Run it yourself

It is one HTML file with no build step. Download the repository and open `index.html`.

To change what it says, edit `TEXT` in the script, which holds both languages. Every `{a|b|c}` is a turning point. Make sure the sentence still works whichever way it goes.

The graphics card draws the letters and lines through WebGL 2, so it stays smooth and sharp on a large screen. The sound comes from the Web Audio API. The only thing it loads from elsewhere is the Newsreader font. If your device is set to reduce motion, the start screen stays still and offers a button that skips to the finished piece.

## Credits

Made by [mehmetemreak](https://github.com/mehmetemreak) with Claude.

Its companion is [The tenth line](https://github.com/mehmetemreak/the-tenth-line), about a machine that judges instead of talking.
