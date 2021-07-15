Panix uses the WebKit style guide, which is also used by SerenityOS. We believe it provides the best looking code while also being the simplest to understand. In order to help new Panix contributors, a `.clang-format` file is provided so that `clang-tidy` can be run on Panix source to have it comply with the style guide.

VSCode and CLion both include extensions (either internal or external) that allow in-IDE formatting of source using `clang-tidy`.

[WebKit Style Guide](https://webkit.org/code-style-guidelines/)

### `.clang-format`:
```
---
Language: Cpp
BasedOnStyle: WebKit
SpaceAfterTemplateKeyword: false
AlignEscapedNewlines: Left
AlignTrailingComments: true
BreakBeforeInheritanceComma: true
BreakConstructorInitializers: BeforeComma
IndentPPDirectives: AfterHash
BreakBeforeBraces: Custom
BraceWrapping:
    AfterFunction: true
NamespaceIndentation: None
```