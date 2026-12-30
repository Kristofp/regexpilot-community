# Translations

The texts of RegexPilot 2, one file per language. English (`en.json`) is the source. The app also speaks Dutch (`nl.json`),
French (`fr.json`) and German (`de.json`).

These are the files that the app itself exports, so you can try a change in the app before you send it.

## Improve a translation, or add a language

1. Take the file of the language, or `en.json` for a new one. For a new one, change `locale` to its code, such as `pl`,
   and `name` to its own name.
2. Translate the texts, not the ids before them. Keep everything in braces, such as `{ $name }`: the app fills it in.
   A text that you leave out stays in English. The names of the blocks stay English in every language.
3. Import the file under Settings → Experimental, and see how it looks.
4. Open a pull request here, or [an issue](https://github.com/Kristofp/regexpilot-community/issues/new/choose) with
   your file.

We read every contribution before it goes into the app.
