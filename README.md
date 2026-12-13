# VSC TagScript

Tag script (`.PRG`) for Visual Studio Code: Tag's own errors as you type, completion and help on
every built-in, one-click Compile to .LIB, and the Tag Dialog Editor.

**Download:** the `.vsix` from the [latest release](https://github.com/yossizahn/vsc-tagscript/releases/latest),
then in VS Code: Extensions › … › Install from VSIX (or `code --install-extension <file>.vsix`).
Don't double-click the `.vsix`: with Visual Studio installed, Windows opens it in Visual Studio's
installer, which refuses it ("One or more extensions are for Visual Studio Code"). More at
[Tag Tools](https://tagtools.yossizahn.tech/#vscode).

## What is here

- [`builtins.md`](builtins.md): the help the extension shows for each of Tag's built-in commands
  and functions (hover, completion, signature help). **Improvements are welcome:** see
  [CONTRIBUTING.md](CONTRIBUTING.md).
- [Releases](https://github.com/yossizahn/vsc-tagscript/releases): the extension.
- [Issues](https://github.com/yossizahn/vsc-tagscript/issues): mistakes in the help, and problems
  with the extension.

The extension itself is not open source; `builtins.md` is, under
[CC BY 4.0](LICENSE.md).
