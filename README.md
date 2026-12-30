<div align="center">

# RegexPilot

**A visual regex editor, builder and tester for Mac that runs your pattern on the real engine.**

[Website](https://regexpilot.com) · [Download](https://regexpilot.com/download) · [Try it in your browser](https://regexpilot.com/#demo) · [Regex tutorial](https://regexpilot.com/learn) · [VS Code extension](https://marketplace.visualstudio.com/items?itemName=regexpilot.regexpilot-2)

</div>

<img src="pictures/app.png" alt="RegexPilot with a date pattern as a railroad diagram; the debugger shows where a test fails" width="100%">

---

## What is this repository?

RegexPilot's source is **closed** and isn't in this repository. Here you find the issue tracker, and two things that
are open: the color **themes** and the **translations**, as plain data under an MIT license (see [License](#license)).

## What RegexPilot does

It turns a regular expression into a **railroad diagram you can edit**. Drag blocks onto a track or paste a pattern, and
read in plain words what every part does.

- **Real engines.** Your pattern runs on the engine your language uses, for all 21 languages. They are inside the app,
  so there is nothing else to install. [Every engine and its version](https://regexpilot.com/engines)
- **Testing.** Matches and groups light up while you type. Keep unit tests with a pattern, and see why one fails.
- **Step-through debugger.** Watch the match move through your text, step by step.
- **Build from examples, simplify and compare patterns.**
- **AI support.** Use your own API key, or a model on your own computer. Your AI apps can also work in RegexPilot
  through MCP.
- **Code** for all 21 languages, and the drawing as PNG or SVG.
- **Private.** No account, no tracking, and it works offline.

The languages: JavaScript, TypeScript, Python, Java, C#, PHP, Go, Rust, Swift, Kotlin, Ruby, PostgreSQL, MySQL, Shell, R,
Dart, Scala, Perl, Elixir, Groovy and Clojure.

The app speaks English, Dutch, French and German.

## Price

JavaScript and TypeScript are free. All 21 languages and everything else are free for 30 days, then **€19 once**.
There is no subscription.

## Download

RegexPilot 2 needs a Mac with Apple silicon (M1 or later) and macOS 14 or later.

- [Download for Mac](https://regexpilot.com/download), signed and notarized by Apple
- With Homebrew:

  ```sh
  brew install --cask kristofp/regexpilot/regexpilot-2
  ```

**Version 1** also runs on Intel Macs. It stays on the
[Releases page](https://github.com/Kristofp/regexpilot-community/releases/tag/v1.5.2). A license for version 1 does not
unlock version 2. See [Coming from version 1](https://regexpilot.com/help/from-version-1).

## VS Code extension

Hover over a regular expression to see it as a drawing, with what it matches in plain words. That needs no app and no
account. With the app you can also edit a pattern there and see your file change.

Install [RegexPilot 2](https://marketplace.visualstudio.com/items?itemName=regexpilot.regexpilot-2) from the Marketplace.

## Reporting a bug or asking for a feature

- [Report a bug](https://github.com/Kristofp/regexpilot-community/issues/new?template=bug_report.md)
- [Ask for a feature](https://github.com/Kristofp/regexpilot-community/issues/new?template=feature_request.md)

Please search the existing issues first. Tell us your version (RegexPilot menu → About RegexPilot), your macOS version,
the programming language you had chosen, and the steps to see the problem.

For a problem with your license or payment, write to support@regexpilot.com. Never put a license key in an issue.

## Themes

[`themes/`](themes/) holds every color theme of the app as a file that you can change and import under Settings →
Appearance. See [`themes/README.md`](themes/README.md) for the list.

## Translations

[`translations/`](translations/) holds the texts of the app in every language it speaks.
[`translations/README.md`](translations/README.md) tells how to improve one or add your own. We read every contribution
before it goes into the app.

## License

The **RegexPilot application** (this repo does not contain its source) is
proprietary, closed-source software.

The contents of **[`themes/`](themes/)** and **[`translations/`](translations/)**
in this repository are licensed under the **MIT License** — see
[`LICENSE`](LICENSE) at the repository root, and the copy inside each of
those two directories.
