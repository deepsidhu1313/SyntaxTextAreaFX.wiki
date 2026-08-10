This page described an old, pre-Maven directory layout and a generator
with a couple of real bugs (a stray leading `|` in the compiled pattern,
among others). Both were fixed in [SyntaxTextAreaFX 1.2.0](https://github.com/deepsidhu1313/SyntaxTextAreaFX/releases/tag/v1.2.0),
which is also when 100 of the 121 languages `LANGS` lists got rules
generated this way. This page now describes that current workflow — see
[Supported Languages](https://github.com/deepsidhu1313/SyntaxTextAreaFX/wiki/Supported-Languages)
for what's already done.

### Project layout

    jsons/                    JSON language definitions (one per language, from gtksourceview)
    java/                     scratch output of Generator — not a source root, gitignored
    src/main/java/in/co/s13/syntaxtextareafx/
        SyntaxTextAreaFX.java     the editor control: LANGS enum, loadLanguage(), IMPLEMENTED set
        langs/                    one Language implementation per supported language
        meta/                     Language interface, Syntax wrapper, Generator tool
    src/main/resources/res/css/default/   per-language CSS themes

### 1. Generate a candidate class

`Generator.generateJavaFiles()` (in `meta/Generator.java` — see its class
Javadoc for the full picture) reads every `jsons/*.json` definition and
writes a `.java` file per language into `java/`. Compile and run it from
the repository root:

    mvn -o -q dependency:build-classpath -Dmdep.outputFile=/tmp/cp.txt
    javac --release 21 -cp "$(cat /tmp/cp.txt)" -d /tmp/out $(find src/main/java -name '*.java')
    java -cp "/tmp/out:$(cat /tmp/cp.txt)" in.co.s13.syntaxtextareafx.meta.Generator

This regenerates **every** language, not just the one you're adding — that's
expected; only take the one you need out of `java/`.

Not every definition is worth generating as-is: languages whose keywords
aren't a flat list in the JSON (most of the C family, for example) come out
with no keyword highlighting at all, and a few definitions embed
gtksourceview template syntax (like `%{valid-name}`) that isn't valid Java
regex on its own — `LANGS.j` is the current example of that.

### 2. Review it, then wire it in

Copy the file you want from `java/` into
`src/main/java/in/co/s13/syntaxtextareafx/langs/`, review it, then in
`SyntaxTextAreaFX.java`:

* add the import,
* add a `case` in `loadLanguage()`:

      case ansforth94:
          syntax = new Syntax(new Ansforth94());
          break;

* add the language to the `IMPLEMENTED` `EnumSet`, so
  `isLanguageImplemented(LANGS.ansforth94)` reports it correctly.

`LanguageImplementationsTest` (in `src/test/`) instantiates every
`Language` implementation and exercises its pattern — run it after wiring
a new one in. It's what catches an invalid generated regex before a caller
does.

### 3. Style it

Each named capture group your `Pattern` declares needs a matching CSS
class in `src/main/resources/res/css/default/<language>.css`, e.g. for a
`(?<COREKEYWORDS>...)` group returning `"core-keywords"` from
`getStyleClass()`:

    .core-keywords {
        -fx-fill: #3D9970;
        -fx-font-weight: bold;
    }

### File-extension detection

`SyntaxTextAreaFX.languageForFile(String fileName)` is the one mechanism
for turning a file name into a `LANGS` value. It matches the extension
against `LANGS` enum names directly first (a file ending in
`.ansforth94` resolves automatically, no extra wiring needed), then falls
back to a curated `EXTENSION_ALIASES` map for real extensions that don't
match the enum name (`.py` -> `python`, `.h` -> `chdr`, and so on), and
recognises bare `Makefile`/`GNUmakefile` by name since they carry no
extension at all.

If you're adding a language whose real-world file extension won't match
its `LANGS` name, add it to `EXTENSION_ALIASES` — don't invent a second
mechanism. This used to be two separate, redundant systems:
`languageForFile`, plus an older `FILE_TYPES`/`ALT_FILE_TYPES`/
`getCodingStyleFromFileType` chain that only ever covered the original 19
implemented languages and silently went stale as the other 100 were
added. They've since been consolidated into the one above.
