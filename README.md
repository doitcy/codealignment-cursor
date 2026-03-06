# Code Alignment for VS Code & Cursor

Port of the C# Code base to TypeScript. Works in **Visual Studio Code** and **Cursor**.

Code alignment is the practice of formatting your code vertically to improve readability. Based on principles borrowed from mathematics and other disciplines, code alignment gives extra meaning to your code by lining up similar data in columns. This is something we do naturally when working with tables and spreadsheets, but unfortunately it doesn't get applied to code often enough.

The usual excuses are, "It's too hard. It takes too long. They don't pay me enough." With this extension, these excuses are no longer valid.

## Current State

Many of Code alignment's best features are currently missing. The plan is to release early and release often, and to eventually reach parity.

- Main code alignment repository: https://github.com/cpmcgrath/codealignment
- Build Server: https://ci.appveyor.com/project/cpmcgrath/codealignment-vscode

## Installation

### In Cursor

1. Open Cursor and go to **Extensions** (Ctrl+Shift+X / Cmd+Shift+X).
2. Search for **Code Alignment** or install from a `.vsix` file (see [Build from source](#build-from-source)).
3. Alternatively, clone this repo and open the folder in Cursor; use **Run > Start Debugging** to run the Extension Development Host with the extension loaded.

### In VS Code

Same as above: install from the marketplace or from a `.vsix` build.

## How to use

1. Open a file with some lines.
2. Select the lines you want to align (or use auto scope selection).
3. Press **Ctrl+Shift+P** (Cmd+Shift+P on Mac) and type **Code Alignment** to see all commands.
4. Or use the default keybindings:
   - **Align by equals**: `Ctrl+=` then `Ctrl+=`
   - **Align by string**: `Ctrl+Shift+=`
   - **Align by space**: `Ctrl+=` then `Ctrl+Space`
   - And more (see Command Palette).

### Commands

| Command | Description |
|--------|-------------|
| Align by string | Align by a custom delimiter string |
| Align by equals | Align on ` =` |
| Align by equals from caret | Same, starting from cursor column |
| Align by period | Align on `.` from caret |
| Align by quote | Align on `"` |
| Align by quote from caret | Same, from caret |
| Align by regex | Align using a regex pattern |
| Align by space | Align on whitespace from caret |

## Build from source

```bash
npm install
npm run compile
```

To create a `.vsix` for installation in Cursor or VS Code:

```bash
npm install -g @vscode/vsce
vsce package
```

Then install the generated `.vsix` via **Extensions → ... → Install from VSIX**.

## License

See [LICENSE](LICENSE).