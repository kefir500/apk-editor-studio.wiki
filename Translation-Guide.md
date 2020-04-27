APK Editor Studio project is translated on [Transifex](https://www.transifex.com/qwertycube/apk-editor-studio/).

## Context

Some strings are ambiguous without a context (nouns or verbs, singulars or plurals, etc.). The **Developer Notes** section will guide you in this situation. These notes are located between the source string and the translation entry field ([screenshot](https://i.imgur.com/NhfhDp2.png)) and will help you to understand the context properly.

#### Important:

Don't forget to pay attention at the **Developer Notes** section to get a better understanding of a context.

## Placeholders

Sometimes you will meet the `%1` (`%2`, `%3`…) constructions in the source strings. They do **not** stand for a percentage; these are placeholders for dynamic values which will be substituted during the run-time.

#### Example:

- `Hello %1, how are you?` will be automatically replaced with:
  - `Hello John, how are you?`
  - `Hello Jane, how are you?`

- `Background color is %1.` will be automatically replaced with:
  - `Background color is red.`
  - `Background color is blue.`
  - `Background color is purple.`

- `Could not open %1.` will be automatically replaced with:
  - `Could not open file.`
  - `Could not open browser.`
  - `Could not open APK Editor Studio.`

#### Important:

- Do **not** type placeholders backwards (`1%` is wrong).
- Do **not** add spaces to placeholders (`% 1` is wrong).
- The only **valid** format for placeholders is `%1`, `%2`, `%3` and so on.

## Shortcuts

Sometimes you will meet the `&` character in unexpected places. This character does **not** stand for a conjunction word "and"; it binds the following letter as a shortcut key. Shortcut keys are used for a quicker access to some actions.

#### Example:

- `&File` — binds the <kbd>F</kbd> key to open the File menu.
- `E&xit` — binds the <kbd>X</kbd> key to exit the application.
- `O&pen Contents` — binds the <kbd>P</kbd> key to open the APK contents.
- `Install &External APK` — binds the <kbd>E</kbd> key to install an external APK.

#### Important:

Defining a shortcut key is up to you (you can even simply omit it), though there are some software standards for all languages.