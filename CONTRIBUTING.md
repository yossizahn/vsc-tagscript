# Improving the built-ins' help

Everything the extension says about a built-in comes from [`builtins.md`](builtins.md). Its
`### Format` section explains how an entry is written. Each entry is our own description; please
don't paste text from Tag's own help files.

## See your edits as you make them

1. Install the extension from the [latest release](https://github.com/yossizahn/vsc-tagscript/releases/latest).
2. Fork this repository and check out your fork.
3. In VS Code's settings, set **`tagScript.builtinsFile`** to your copy of `builtins.md`.

Each time you save `builtins.md`, the extension checks it and shows any problem on the entry's
`## name` line, and hovers, completion and signature help in your `.PRG` files use your text at
once. Clear the setting to go back to the extension's own help.

## What the check holds you to

Every built-in of Tag 3.99 has exactly one entry, spelt as Tag spells it, and each entry has:

- a `status:` line, and a summary (the first paragraph);
- one `- n` line for every argument Tag has, with the argument's keyword as its name, a type that
  gives the kinds of value Tag accepts there, and `?` unless Tag requires it;
- `returns:` for a function, none for a command.

The wording, notes and examples are free. Pull requests are checked by the same rules
(`tag-lsp spec --check builtins.md`; `tag-lsp` is in the extension's `bin` folder).

## Sending a change

Open a pull request with your edit, and say in it how you know: tried in Tag (which version), or
from Tag's own help. If you're not sure of something, open an issue instead.

By sending a pull request you agree that your change is published under the
[license](LICENSE.md) of this repository, CC BY 4.0, and may be shipped in the extension.
