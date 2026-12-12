# Tag script built-ins

Our own description of every built-in command and function of Tag 3.99's script language, with
a type for each argument and return value. VSC TagScript shows it in hovers, completion and
signature help (it holds no text of Tag's). Each entry is checked against Tag's own list of
built-ins: names, argument numbers, keywords, types, REQUIRED. Check an edited copy with
`tag-lsp spec --check builtins.md`, or see it live in VS Code with the `tagScript.builtinsFile`
setting.


### Format

```
## name                         one entry per built-in, spelt as COMMAND.DAT has it
status: checked | code | doc     compared with the running Tag / worked out, not yet compared / COMMAND.TXT only
since: 3.93                      the Tag version that added it, when known

Summary sentence (the first paragraph).

More paragraphs.

- 0 `text?: number | string` — what the argument is (arg number, then its declaration)
  continuation lines indented two spaces
- 2 `at?: (x: int, y?: int)` — a keyword argument: the name is its keyword
- 3 `title?: string` since 3.96 — an argument added in a later version than its built-in

returns: `int` — what a function gives (functions only)

### Notes / ### Errors / ### Example   free markdown up to the next entry
```

Versions come from COMMAND.TXT's notes ("Version 3.95", the `***** version 3.93 *****` headers)
and from comparing 3.99's COMMAND.DAT with TagXP's (3.98): WindowGroup, GetTime's fourth argument
and the string forms of border TYPE, insert TABLE and FindTag's index are 3.99. A built-in with no
`since:` was there before 3.93: the built-ins are numbered in the order they came, and the first
3.93 one is 120 (KeyDown). Values or uses added later are noted in the
text as "(3.96)".

### Types

| Type | Mask | What |
|---|---|---|
| `int`, `real`, `byte`, `boolean`, `number` | NUMERIC | `number` is any of them. A built-in that wants a whole number truncates (`2.7` → 2). Units make reals: `1in` = 72.27, `1cm` = 28.45, `2:3pc` = 27 (pt) |
| `string` | STRING | a literal or a string variable |
| `selection` | SELECTION | a range in a text or a string: a SELECT variable, `range()`, `tail()`, `find()`. A string **variable** passes too (all of it), and a TEXT (all of it); a string **literal** doesn't (`String parameter invalid`) |
| `pointer`, `pointer<T>` | POINTER | `addr x`, `addr var("name")`, `LibFunc(...)`; `pointer<T>`: one that points at a T (`pointer<text \| page>`), so `p^` is a T |
| `text`, `page`, `dialog`, `lib`, `gvar`, `object` | OBJECT | global objects; `object` is any of them |
| `"LIT"`, `0` | STRING / NUMERIC | only these values mean something (Tag doesn't check them before the call) |
| `flag` | (none) | a keyword with no value (`heb`): written `heb?` |
| `var T` | LVALUE | must be a variable, which the built-in reads or changes |
| `out T` | LVALUE | must be a variable, which the built-in sets |
| `T[]` | | a whole array: only inside `var` / `out` |
| `(x: int, y?: int)` | | the comma-separated values of one argument (`at 10, 20`); `...n: int` any number of them |
| `void`, `null`, `any` | | no value / the null value / anything |

Tag checks an argument's kind when the line runs, not when it compiles: a wrong kind
stops the script with `Numeric (14) / String (15) / Selection (25, 46) parameter invalid in
command or function.`, `Command or function expects variable, not value.` (13) or `Array variable
invalid ...` (16).

Commands take their arguments in any order: a keyword starts one, values without a keyword are
argument 0, an argument given twice is `Duplicate parameter: X` (compile error), a missing
REQUIRED one `Command missing required parameter.`. Functions take theirs by position, all
optional unless the entry says otherwise; a missing one the function needs is `Not enough
parameters.`.

## beep
status: code

Plays a tone or one of Windows' message sounds.

Each value of argument 0 (and FR) makes one sound, in turn: `beep 10,2,5,10 fr 600,0,900,1200`
plays four.

- 0 `duration?: (...n: number)` — Length of each tone in 1/20 s, at most 20 (1 s); none: a short tone.
  A negative value plays a Windows sound instead (no length): -1 critical stop (MB_ICONHAND), -2
  exclamation, -3 asterisk.
- 1 `fr?: (...hz: number)` — Frequency of each tone in Hz, 37 to 32,767; 300 when not given. 0 is
  silence for that duration. Ignored for the negative sounds.

### Example
```tag-script
beep 10, 2, 5, 10 fr 600, 0, 900, 1200
beep -2
```

## global
status: checked

Makes a global variable: one that lives until it is closed or Tag ends, seen by every script.

The name is a **string** (a literal or a string variable). Only one variable per command: the first
type keyword given (in the order BYTE, BOOLEAN, INT, REAL, STRING, SELECT, POINTER) and only its
first name; the rest are ignored without an error. Declaring a name again replaces the variable
(its value starts over), unless it is LOCKED.

- 1 `byte?: string` — Name of a BYTE variable.
- 2 `boolean?: string` — Name of a BOOLEAN variable.
- 3 `int?: string` — Name of an INT variable.
- 4 `real?: string` — Name of a REAL variable.
- 5 `string?: string` — Name of a STRING variable.
- 6 `select?: string` — Name of a SELECT variable.
- 7 `pointer?: string` — Name of a POINTER variable.
- 12 `id?: int` — A user id, 1 to 4,294,967,295: `close all ... id n` and `var("", "", n)` find it.
- 13 `hidden?` — Not listed in Window › Show window (Ctrl+K), nor counted by `var(0)` / `var(n)`.
- 14 `locked?` — Can't be replaced by another `global` of that name; `var(0)` / `var(n)` don't
  count it.
- 15 `dim?: (...size: int)` — Makes an array, up to 3 dimensions: `dim 3` or `dim 4, 5`.

### Notes
- `global int "a", "b"` makes only `a`; write one `global` per line.
- In the script, use the global by its bare name (`a := 5`). A name the file doesn't declare is
  looked up as a global when the line runs: `Global symbol a does not exist.` if there is none.
- To make a global only once: `if not IsGlobal("x") then` … `global string "x"`.

### Example
```tag-script
global int "g_count"
global string "g_names" dim 10 hidden
g_count := g_count + 1
```

## close
status: checked

Closes a global object or variable: a text, page, dialog, library or global variable, or all of
one kind.

- 0 `what?: var (number | string | selection | pointer | object)` — The global itself (`close gx`,
  `close p^`, `close var("name")`), not its name as a string (`close "gx"` is `Command or function
  expects variable, not value.`). It closes that object only, not other globals of the same name.
  A null reference (`var()` found nothing, a null pointer's `^`) closes nothing, without an error.
- 1 `all?: (...kind: "TEXT" | "GVAR" | "PAGE" | "DLOG" | "LIB")` — Closes every global of these
  kinds (with ID, only those with that id). Tag's own locked texts (`clip`, `find...`) are skipped.
- 2 `id?: int` — With ALL: only the globals made with this id (`global ... id n`, `new ... id n`).

### Example
```tag-script
close all "TEXT", "PAGE" id 7
close var("myDialog")
```

## use
status: doc

Not implemented in Tag: compiles, and does nothing.

- 0 `what: var (number | string | object)` — A variable or object (REQUIRED by the compiler).

## sizeof
status: code

The size of an array: its number of elements, its number of dimensions, or the size of one
dimension.

- 0 `array?: var (number | string | selection | pointer)` — The array variable (a whole array: no
  index). A plain variable counts as one element.
- 1 `dim?: -1 | 0 | 1 | 2 | 3` — -1 or none: all the elements; 0: the number of dimensions; 1, 2, 3:
  the size of that dimension.

returns: `int` — The count.

### Example
```tag-script
int a[4, 5]
n := sizeof(a)        ; 20
d := sizeof(a, 0)     ; 2
w := sizeof(a, 2)     ; 5
```

## dialog
status: code

Makes a dialog box from a template: a DLOG global object, shown with `ModalDlg` or `show`.

The template is Tag's dialog language (DIALOG.DOC): `dlog nm bo=... ti="..."` then the items. A
template with an error stops the script with `Invalid keyword in dialog TEMPLATE: ...`.

- 0 `name: string` — The dialog's global name; `var("name")` finds it, `close` removes it.
- 1 `template?: string` — The template text. Long templates are built up in a string variable
  (one line of a script holds at most a few hundred characters).
- 2 `visible?` — Shows it at once, modeless (else it stays hidden until `ModalDlg` or `show`).
- 3 `quietmode?` — Makes the dialog without its usual messages.
- 4 `id?: int` — A user id, as for `global`.

### Notes
- A long label in a shown dialog can crash TagXP; keep labels short.
- `^` in a label starts a formatting code (`^!` bold, `^.` leader).
- In a `heb` dialog, Latin letters in a label show reversed.
- A dialog made in the same function is reached as `var("d")`.

### Example
```tag-script
dialog "d" template "dlog nm bo=100 ti='Hello' cf=0,0 cs=10,10" + chr(13) + "st=p bo=40 la='OK',1,f"
r := ModalDlg(var("d"))
close var("d")
```

## show
status: code

Shows a window (text, page, global string, dialog) or changes how it is shown: position, size,
modes of a text window, scale and guides of a preview.

- 0 `what?: var (number | string | object)` — The object (`show t^`, `show var("x")`). A global
  string opens its plain editor window.
- 1 `at?: (x: int, y?: int)` — Position in screen pixels; -1 keeps that coordinate. x = -2 … -9 puts
  a page or dialog at a fixed place: -2 top middle, -3 top right, -4 middle left, -5 centre, -6
  middle right, -7 bottom left, -8 bottom middle, -9 bottom right.
- 2 `size?: (width: int, height?: int)` — Size in screen pixels; a negative value keeps that one.
- 3 `commands?` — Shows the hidden commands line of a text window.
- 4 `iconic?` — Minimized.
- 5 `scale?: number` — Preview (and, since 3.95, text) scale; 0 fits the page to the window.
- 6 `position?: int` — Text window: scrolls so this text position is at the top.
- 7 `cursor?: 0 | 1` — 0 arrow, 1 wait (hourglass).
- 8 `ruler_hebrew?: 0 | 1` — Ruler direction: 0 left to right, 1 right to left.
- 9 `bottom?: (depth: number, rgb?: int)` — Preview: draws the bottom boundary at this depth, red
  by default; rgb as CLR in a style sheet (777 = white, invisible).
- 10 `grid?: boolean` — Preview: grid on / off.
- 11 `frames?: boolean` — Preview: frames on / off.
- 12 `mode?: (...m: string | int)` — Text window modes. As strings: "COMMANDS", "ACCENTS",
  "RULER", "ATTR", "WYSIWYG", "ONELINE", "OVERWRITE", "KBD2", "ACCENT_JUMP" and "ACCENT_SWAP"
  (3.95), "HEB_PG" and "SPLIT" (3.96), each with `~` to turn it off ("~RULER", 3.95); "FREEZE"
  (3.98) stops redrawing ("FREEZE x" for x ms), "~FREEZE" redraws. As numbers (3.95): one per mode
  in that order, 1 on, 0 off, -1 as is.
- 13 `window?: 1 | 2` since 3.96 — A split text window: which half. Otherwise the half that last had the focus.
- 14 `level?: "SAME" | "BOTTOM"` since 3.98 — "SAME" keeps the window's place in the stack (a hidden window
  stays hidden); "BOTTOM" sends it behind all others. Not for dialogs.

### Example
```tag-script
show t^ mode "commands", "oneline"
show p^ at -5 scale 0
```

## hide
status: code

Hides a window without closing its object.

- 0 `what: var (number | string | object)` — The object (REQUIRED).

## msg
status: checked

Shows a message box with an OK button and waits for it.

- 0 `text?: number | string` — The message; a number (since 3.96) shows as a number (`msg 1in` shows 72.269997).
  CR starts a new line.
- 1 `heb?` — A Hebrew box (right to left).
- 2 `at?: (x: int, y: int)` — The box's position in screen pixels.
- 3 `title?: string` since 3.96 — The box's title (default "Tag").

### Notes
- A selection (`range(...)`) isn't a string here: assign it to a string variable first.
- `msg 1, msg 2` is `Duplicate parameter:`: one command per statement.

### Example
```tag-script
msg "Saved " + name title "Backup" heb
```

## open
status: code

Opens a file as a global object: a `.I` text, a `.D` page, a `.LIB`, or any other file as a global
string (GVAR) holding its bytes.

A text opens as a TEXT global named by its internal name; a plain file as a GVAR named by its file
name and extension, in the file's own case. Opened texts have no window unless VISIBLE is given.
When the open fails, `fail()` is true afterwards.

- 0 `file: string` — The file name (REQUIRED). `/` works as `\`; `//name` is in Tag's folder.
- 1 `visible?` — Opens a window for it.
- 2 `iconic?` — The window minimized.
- 3 `as?: string` — The global name to give it instead (a text saves with this TEXT name).
- 4 `searchpath?` — Looks in the current folder, then Tag's folder, then PATH.
- 5 `resource?: string` — Not used.
- 6 `type?: string` — Not used.
- 7 `id?: int` — A user id, as for `global`.
- 8 `getobject?: out pointer<text | page | lib | string>` since 3.95 — Set to point at what was opened (0 when the open failed). One
  value only: `getobject p, i` stops with `Numeric parameter invalid`.
- 9 `error?: out int` since 3.95 — Set instead of showing an error box: 0 opened, 1 can't open, 2 already open
  (a `.I` text).

### Example
```tag-script
pointer p
int e
open GetTagDir() + "addon.ini" getobject p error e
if e = 0 then show p^
```

## new
status: code

Makes a new, empty text (TX) or preview page (PG) as a global object.

- 0 `name: string` — Its global name (REQUIRED); a string literal or variable.
- 1 `tx?` — A text.
- 2 `pg?` — A page (preview).
- 9 `id?: int` — A user id, as for `global`.
- 10 `hidden?` — Not listed in Window › Show window (Ctrl+K).
- 11 `size?: (width: number, height?: number)` — A text: its line length. A page: its width and
  height.
- 12 `eng?` — Left to right (a page: its ruler).
- 13 `heb?` — Right to left.
- 14 `visible?` — Shows its window.
- 15 `iconic?` — Its window minimized.

### Notes
- A window made by `new` in the same function isn't known by name when that function compiles: use
  `var("name")`.
- `new tx "clip"` (a name of Tag's own texts) makes nothing.

### Example
```tag-script
new tx "work" hidden heb
range(0, 0, var("work")) := "שלום"
```

## len
status: checked

The length of a string or a selection, in characters (bytes).

- 0 `s: string | selection` — A string or a selection; a TEXT gives the text's length. A SELECT
  variable never set gives 0.

returns: `int` — The length.

## range
status: checked

A selection from `start` to `end` in a string or text: read it, or assign to it to replace that
part (`range(1, 3, s) := "xy"`).

Positions count from 0, relative to `in` (`range(1, 3, w)` of "abcdef" is "bc"). Out-of-range
positions are clamped; `start > end` gives the empty selection (0, -1), which tests false, and
assigning it to a string leaves the string as it was.

- 0 `start: int` — First position.
- 1 `end: int` — Position after the last character.
- 2 `in?: selection` — The string variable, text or selection to take it from; none: the active
  text window.

returns: `selection` — The range. It is a selection, not a string: compare it after assigning it
  to a string variable (`c := range(k, k + 1, s)`, then `if c = "|"`).

## tail
status: checked

The selection from a position to the end of a string or text.

- 0 `start: int` — First position, relative to `in`.
- 1 `in?: selection` — The string variable, text or selection; none: the active text window.

returns: `selection` — From `start` to the end. `tail(2, "abc")` is `String parameter invalid`:
  use a variable.

## reverse
status: checked

Reverses each line inside a selection of a string variable, in place; the line ends between them
stay where they are.

- 0 `sel?: selection` — A selection in a string variable: `reverse s`, `reverse range(1, 4, s)`. An
  invalid range does nothing; a string literal is `String parameter invalid`.

### Example
```tag-script
s := "abc" + chr(13) + "def"
reverse s           ; "cba\rfed"
```

## just
status: code

Justifies (re-breaks) the lines of a text, as Ctrl+J does, with optional line length and indents,
and reports where the text went (for text boxes and depth fitting).

It starts at the line holding the selection's start. A caret runs to the next page break or the
end of the text (Ctrl+J stops at the paragraph end), unless PR or LN limits it. LL / IL / IR hold
for every line instead of the paragraphs' own values. DP, OUTSEL, NEWCOL and NOJUST are checked
against TagXP.

- 0 `sel?: selection` — The range to justify; none: the active text's selection.
- 1 `ll?: (...measure: number)` — Line length. Several values are runs, as in a style sheet:
  measure, number of lines, measure, number of lines, … (two values: the second is ignored).
- 2 `li?: (...measure: number)` — Left indent, the same way (also `il`).
- 3 `ri?: (...measure: number)` — Right indent, the same way (also `ir`).
- 4 `ln?: int` — Stops after this many lines.
- 5 `pr?: int` — Stops after this many paragraphs.
- 6 `dp?: number` — Stops after the line that reaches this depth (pt). Negative: counts a paragraph
  of n columns as 1/n.
- 7 `outsel?: out (selection | selection[])` — Set to the range that was justified. With text
  boxes, an array: one selection per box; empty boxes get an empty selection at the end of the last
  one used.
- 8 `newcol?: out real[]` — With text boxes, a whole REAL array: per column (line number, x, y).
  With -1 in its first element: the column markers, as for `paste` NEWCOL.
- 9 `nojust?` — Measures without re-breaking: OUTSEL, NEWCOL and DP describe the lines as they are,
  and the text isn't changed.
- 10 `ignore?: (...what: "BOX" | "CODE" | "LL" | "IL" | "IR" | "X" | "Y" | "HIL" | "HIR" | "DROP")` since 3.96 —
  Leaves these out: BOX runaround frames, CODE style-code tags (all of LL … HIR), single items of a
  code, DROP drop caps.

### Example
```tag-script
select s
just range(a, b, t) dp 30pc outsel s nojust
```

## paste
status: code

Pastes a range of a text onto a preview page, laid out as Tag prints it. `fail()` is true when it
didn't fit (the page is full).

- 0 `sel?: selection` — The text to paste; none: the active text window's selection.
- 1 `to?: page` — The page; none: the active page.
- 2 `at?: (x: number, y: number)` — Where on the page; none: (0, 0).
- 3 `heb?` — x is measured from the right margin.
- 4 `baseline?` — y is the first line's baseline (else the top of its leading).
- 5 `id?: int` — An id for the pasted block.
- 6 `addlead?: var real[]` — A REAL array: leading to add, one element per line.
- 7 `newcol?: var real[]` — A REAL array of triples that break the text into columns. (line, x, y):
  line n starts a column at x, y (relative to AT). (-line, mask, value): a column marker at line
  `line`, mask bits 1 = a Y marker (not X), 2 = has a value, 4 = relative to the baseline; (-1, 0,
  0) is `<TBX>`, (-20, 2, 150) `<TBX 150>` at line 20, (-20, 1, 0) `<TBY>`.
- 8 `depth?: (...d: number)` — The depth(s) to fill.
- 9 `bounds?: out (real | real[])` — A REAL variable gets the natural depth; an array gets natural,
  achieved, minimum and maximum depth.
- 10 `error?: out int` — Planned in Tag; not set.
- 11 `nopaste?` — Doesn't paste: only fills BOUNDS and ERROR (a page is still needed).
- 12 `codes?: boolean` — Non-zero: keeps codes and remarks in the page object.
- 13 `sidenotes?: var real[]` — A REAL array of pairs (column x, side-note x), relative to AT: a side
  note of a line starting at the first x goes at the second.
- 14 `scale?: number` — Scale of the pasted block.
- 15 `rotate?: (degrees: number, x?: number, y?: number)` — Counter-clockwise rotation, around (x, y);
  none: around AT.

### Example
```tag-script
real b[4]
paste range(s, e, t) to p^ at 0, 0 depth 40pc bounds b
```

## print
status: code

Prints a file or a page, or controls a print job. `fail()` is true when printing failed.

- 0 `what?: string | page` — A file name or a page object.
- 1 `noinit?` — Doesn't send the printer's initialization string.
- 2 `to?: string` — A file or port to print to.
- 3 `jobname?: string` — Starts a job with this name.
- 4 `cancel?` — Cancels the current job.
- 5 `spool?` — Adds this page to the current job.
- 6 `endjob?` — Ends the current job.
- 7 `scale?: number` — Scale, 1 by default (on top of the Windows driver's own).
- 8 `cliprect?: (left: number, top: number, right: number, bottom: number)` — Prints only this
  rectangle (scaled with SCALE).
- 9 `device?: string` — The Windows printer's name; none or "": the current one.
- 10 `paper?: int` — Windows paper size constant; 0 the default.
- 11 `angle?: 0 | 1 | 2` — 1 portrait, 2 landscape, 0 the default.
- 12 `duplex?: 0 | 1 | 2 | 3` — 1 one side, 2 duplex, 3 duplex turned 180°, 0 the default.
- 13 `dpi?: int` — Resolution; 0 the default.
- 14 `bin?: int` — Windows paper bin constant; 0 the default.

### Example
```tag-script
print p^ jobname "Book" device "Microsoft Print to PDF"
print p2^ spool
print endjob
```

## descend
status: checked

The text position reached by going down a given depth: the start of the last line whose baseline is
at most `amount` below the start of the selection's first line.

It looks to the end of the selection's last line; with an empty selection (a caret), to the next
page break. A limit smaller than the first line's height gives that line's start.

- 0 `amount: number` — The depth to go down, in pt (16.16 precision).
- 1 `sel?: selection` — Where to start (and stop); none: the active text's selection, whose caret
  then moves to the result.
- 2 `columns?: boolean` — Non-zero: a paragraph of n columns counts 1/n.

returns: `int` — The position. A selection of a string, or an invalid range, gives 0.

## StartLine
status: checked

The position of the start of the line holding a position.

In a string a line starts after CR or LF; in a text, after CR.

- 0 `pos?: int` — The position (truncated, clamped to the text); none: the selection start of the
  active text.
- 1 `in?: string | text` — A string or a text; none: the active text window, whose caret moves to
  the result.

returns: `int` — The position. `fail()` isn't set.

## EndLine
status: checked

The position of the end of the line holding a position: its CR, or the end.

In a string only CR ends a line (`EndLine(0, "ab\ncd")` is 5).

- 0 `pos?: int` — The position; none: the selection start of the active text.
- 1 `in?: string | text` — A string or a text; none: the active text window, whose caret moves.

returns: `int` — The position of the CR, or the length.

## NextLine
status: checked

The position of the start of the next line: just after the line's CR (and one LF right after it).

- 0 `pos?: int` — The position; none: the selection start of the active text.
- 1 `in?: string | text` — A string or a text; none: the active text window, whose caret moves.

returns: `int` — The position; the length when there is no CR.

## TopPage
status: checked

The position of the start of the page holding a position (pages as the text's page breaks make
them).

- 0 `pos?: int` — The position; none: the selection start of the active text.
- 1 `in?: text` — The text; none: the active text window, whose caret moves to the result.

returns: `int` — The page's start.

## BotPage
status: checked

The position of the start of the last line of the page holding a position.

- 0 `pos?: int` — The position; none: the selection start of the active text.
- 1 `in?: text` — The text; none: the active text window, whose caret moves to the result.

returns: `int` — The start of the line before the next page's start.

## PrevPage
status: checked

The position of the start of the page before the one holding a position.

- 0 `pos?: int` — The position; none: the selection start of the active text.
- 1 `in?: text` — The text; none: the active text window, whose caret moves to the result.

returns: `int` — The previous page's start; 0 on the first page.

## NextPage
status: checked

The position where the next page starts (the end of the page holding a position).

- 0 `pos?: int` — The position; none: the selection start of the active text.
- 1 `in?: text` — The text; none: the active text window, whose caret moves to the result.

returns: `int` — The next page's start; the text's length on the last page.

## attr
status: code

Sets character and paragraph attributes on a range of a text (or the typing attributes at a caret).

FONT … WSA are per language: one value sets Hebrew and English; a second value 1 sets only Hebrew,
2 only English (`attr ft 5, 1`).

- 0 `sel?: selection` — The range; none: the active text's selection.
- 1 `font?: (n: int, lang?: 1 | 2)` — Font number (also `ft`).
- 2 `style?: (n: int, lang?: 1 | 2)` — Style number.
- 3 `size?: (pt: number, lang?: 1 | 2)` — Point size (also `sz`).
- 4 `xscale?: (percent: number, lang?: 1 | 2)` — Horizontal scale (also `xs`).
- 5 `slant?: (n: number, lang?: 1 | 2)` — Slant (also `sl`).
- 6 `wsa?: (n: number, lang?: 1 | 2)` — Space added between letters (also `add`).
- 7 `space?: number` — Word space (also `ws`).
- 8 `minspace?: number` — Minimum word space (also `min`).
- 9 `maxspace?: number` — Maximum word space (also `max`).
- 10 `letterspace?: number` — Automatic letter spacing (also `ls`).
- 11 `lead?: number` — Leading (also `ld`).
- 12 `ascent?: number` — Raise (superscript) (also `sup`).
- 13 `lang?: 0 | 1` — Direction: 0 left to right, 1 right to left.
- 14 `just?: 0 | 1 | 2 | 3 | 4` — Paragraph justification: 0 ragged, 1 full, 2 left, 3 right, 4
  centre.
- 15 `code?: (code: string, ...only: string)` — Applies a style code's attributes (`attr code
  "12"`). Line length only with "LL". The other values limit it to some attributes: "ft", "style",
  "sz", "xs", "sl", "add" (with H or E for one language: "ftH", "szE"), and "sp", "ls", "ld",
  "sup", "lang", "LL", "just".

### Example
```tag-script
attr range(s, e, t) ft 5, 1 sz 12
attr code "12", "ft", "sz"
```

## SetSel
status: code

Selects a range in a text window or a global string's window, and returns it.

Since 3.94 it also works in a global string's window. Since 3.6 a start after the end hides the selection (`SetSel(1, 0, t)`, `SetSel(-1)`); it shows again on a
new SetSel, a click, or `show`.

- 0 `from?: int | selection | string` — The start position, or a whole selection (`SetSel(range(5,
  6, t))`).
- 1 `to?: int` — The end position.
- 2 `in?: selection | string` — The text or global string; none: the active text window. A text
  window then scrolls to show the selection (a string's window always does).

returns: `selection` — The selection made.

### Notes
- To call it only for its effect, write `? SetSel(p)`, not `x := SetSel(p)` with an undeclared `x`.

## PageBreak
status: code

Adds, deletes or renumbers page breaks in a text.

The first keyword given counts, in the order PG (or no keyword), CLEAR, RENUMBER, ADD.

- 0 `sel?: selection` — Where; none: the active text's selection. PG makes the break after the line
  of its start.
- 1 `pg?: int` — Makes a break, its page numbered n (a break already there only gets the number).
- 2 `clear?` — Deletes the break after the caret's line, or every break inside the range.
- 3 `renumber?: int` — Numbers the breaks of the range's pages n, n + 1, ….
- 4 `add?: int` — Adds n to the numbers of the range's pages (not with RENUMBER).

## FindPage
status: checked

The position where the page numbered n starts.

- 0 `n: int` — The page number (truncated, cut to 16 bits).
- 1 `in?: text` — The text; none: the active text window, whose caret moves to the page.

returns: `int` — The start of the first page numbered n; -1 if there is none.

## export
status: checked

Writes a text, or a range of it, to a text file or the clipboard (not Tag's binary `.I`). `fail()`
is true when ERROR is set.

The kind of output is the first of TEXT, CODES, SEEN_CODES given; with none of them, style codes
and the attributes no code gives.

- 0 `sel?: selection` — The range of a text (3.98); none: the **whole** active text (not its selection). A
  selection of a string is an error.
- 1 `to?: string` — The output file; since 3.98 "cb:" / "cb:text" the clipboard as text, "cb:uni" as
  Unicode, "cb:rtf" as RTF. None: the text's name up to its first `.`, plus `.asc`, in the current
  folder.
- 2 `text?` — Only the characters (with the ENG / HEB markers), no codes or attributes.
- 3 `seen_codes?` — The style codes Ctrl+R shows, and no attributes (COMMAND.TXT says it writes
  them).
- 4 `attributes?` since 3.97 — All attributes, also those codes give; with CODES / SEEN_CODES, the codes too.
  Not with TEXT.
- 5 `codes?` — All style codes, also the hidden ones, and no attributes (COMMAND.TXT says it
  writes them).
- 6 `rtf?` — As RTF (needs Tag's t2r.dll).
- 7 `error?: out int` since 3.98 — Set instead of showing an error box: 0 ok, 1 the range is backwards, 2 an
  unknown `cb:` format, 3 the file can't be created, 4 no DLL for the format (RTF); COMMAND.TXT
  also lists -1 disk full, -2 no style sheet, 5 / 6 the DLL failed, 7 out of memory, 8 / 9 the
  clipboard. Without ERROR, a file that can't be created shows a box and ends the script.
- 8 `map?: (...map: string)` since 3.98 — 3.99: overrides TAG.INI's [EXPORT ASCII] character maps:
  "HEB=X.MAP", "ENG=Y.MAP" (or several in one string, separated by CR or LF); an empty file name is
  the identity map. Files are in the current folder, or Tag's with a `//` prefix. TagXP accepts
  and ignores it.

### Example
```tag-script
int e
export range(a, b, t) to "cb:" text error e
```

## insert
status: code

Inserts a special item into a text at a position: fixed space, rule, leading, leader, or a tag
(style code, drop cap, note link, chapter, remark, assignment, paragraph or line code).

- 0 `sel?: selection` — Where; none: the active text's selection.
- 1 `kern?: number` — A fixed space of this width.
- 2 `hrule?: number` — A horizontal rule of this length.
- 3 `vrule?: number` — A vertical rule of this length.
- 4 `lead?: number` — Leading added before the line (also `ald`).
- 5 `postlead?: number` — Leading added after the line (also `pld`).
- 6 `leader?: int` — A leader: a character code > 32 (dots of it), 32 a leader space, 0 a leader
  line.
- 7 `cleader?: int` — A centred leader, as LEADER. 3.99: with TABLE 1, a full leader.
- 8 `tag?: string` — A tag, by kind (two letters are enough): "CODE" a style code (INDEX its
  number), "DROP" a drop cap (INDEX the lines to indent), "NOTE" a note link (TABLE the reference
  table), "CHAPTER" a chapter marker, "REMARK" hidden text (INDEX the text), and in 3.99 "ASSIGN" (a
  memory: INDEX its name, TABLE its value), "PARA" (INDEX an attribute, TABLE its values: `index
  "WS" table 0.3, 0.5, 1.5`), "LINE" (INDEX LL / IR / IL / IB / HIR / HIL / HIB, TABLE the measure).
  For `find` (3.96): wildcard tags "?CODE", "?DROP", "?NOTE", "?CHAPTER", "?REMARK", "?X", "?Y", "?LEADER",
  "?CLEADER", "?BORDER", "?BOX", "?GRAPHIC", "?ASSIGN", "?PARA", "?LINE" (TABLE 0-126 narrows
  "?CODE", "?NOTE", "?CHAPTER"; none matches any table).
- 9 `weight?: number` — Thickness of a rule or leader line.
- 10 `gray?: number` — Gray level of a rule.
- 11 `width?: number` — A leader's dot width, or the minimum width of a leader space or line, in
  ems (under 4).
- 12 `index?: int | string` — With TAG: the code number, name, lines or text (see TAG).
- 13 `table?: (...v: number | string)` — With TAG: the table or value(s) (see TAG). Strings since 3.99 (TagXP's COMMAND.DAT takes only
  numbers).
- 14 `visible?` — The tag shows in the text window.
- 15 `inactive?` — The tag is inactive.

### Example
```tag-script
insert tag "code" index 12
insert tag "assign" index "abc" table 1.23
insert range(p, p, t) hrule 10pc weight 0.5
```

## chr
status: checked

The one-character string of a character code.

- 0 `code: int` — 0 to 255 (Tag's bytes: Hebrew letters are 128-154 in a DOS-Hebrew script).

returns: `string` — The character. `chr("a")` is `String parameter invalid`.

### Example
```tag-script
path := "C:" + chr(92) + "TAG"   ; a backslash
```

## compile
status: checked

Compiles script source into a library (LIB) object, to run later with `run`.

Without TO it only compiles: errors show, nothing is kept.

- 0 `source?: string` — Source code to compile (with FUNC … END FUNC, lines ending in CR LF).
- 1 `file?: string` — A .PRG file to compile instead.
- 2 `to?: string` — The LIB object's global name.
- 3 `id?: int` — A user id, as for `global`.

### Example
```tag-script
compile file "TOOLS.PRG" to "tools"
run tools func "Main"
```

## run
status: checked

Runs a script: source code, a compiled library, or a .PRG / .LIB file.

Module variables start over on every `run file`. A file only in Tag's folder is found too.

- 0 `script?: string | object` — Source code to run (it must have a FUNC: `run "msg 8"` is
  `Statement must be inside function block.`), or a LIB object.
- 1 `file?: string` — A .PRG or .LIB file to run.
- 2 `func?: int | string` — The function to run: its name (any case), or its number (0 the first);
  none: the file's first function.
- 3 `args?: number | string | object` — Not used.

### Notes
- A .PRG with LF-only line ends stops with `Invalid command. (Line 0)`.
- Put the entry function first in a file run without FUNC.

### Example
```tag-script
run file "C:/TAG/X.PRG" func "Save"
```

## save
status: code

Saves a text, page or global string to its file, or to a new one.

- 0 `what: string | object` — The object to save (REQUIRED).
- 1 `to?: string` — A file name to save to instead.

## create
status: code

Creates a file. A name ending in `.I` makes an empty Tag text file. An existing file is left alone,
unless NEW is given.

- 0 `file?: string` — The file name.
- 1 `new?` — Replaces the file even if it exists.

## fail
status: code

Whether the last OPEN, IMPORT, EXPORT, PRINT, CD (and SetWCB) failed.

returns: `boolean` — 1 if it failed, else 0.

### Example
```tag-script
open "BOOK.I"
if fail() then msg "Can't open BOOK.I"
```

## odd
status: checked

Whether a whole number is odd.

- 0 `n: int` — The number. A real isn't truncated first: `odd(2.5)` is 0.

returns: `boolean` — 1 if odd.

## NumToHeb
status: code

Writes a number as a Hebrew numeral (letters) or as a Roman numeral.

- 0 `n: int` — 1 to 9999.
- 1 `mask?: int` — Bits: with 4 off, a Hebrew numeral: 1 Tag's Hebrew codes (else IBM / DOS
  Hebrew), 2 "clean language" (avoids letter combinations that spell unfit words), 8 writes 1000 /
  1100 / 1200 as tav-tav-resh / tav-tav-shin / tav-tav-tav. With 4 on, a Roman numeral: 1 upper
  case (else lower).

returns: `string` — The numeral.

## ModalDlg
status: checked

Shows a dialog box and waits until one of its items is used; returns that item.

- 0 `dlg: dialog` — The dialog (`var("d")`).
- 1 `events?: int` — Which items end the wait (bits): 1 push, text or icon button, 2 check box, 4
  radio button, 8 edit field, 64 the F1 key, 128 combo box.
- 2 `enable?: var (dialog | string)` — A dialog, or (since 3.96) a global string, to keep enabled meanwhile.

returns: `int` — The item number; with F1, minus the item. Esc and the X give 2.

## SetDlgText
status: checked

Puts text into a dialog item (edit field, button, combo box list), deletes combo items, sets a
text button's colour, or puts an image in an image button.

- 0 `dlg: dialog` — The dialog.
- 1 `item: int` — The item number.
- 2 `value: string | number` — A string: the text of a button or edit field, or items to insert in
  a combo box (several separated by CR or LF); an image button (`st=i`, 3.97): a BMP file (current
  folder, then Tag's; `//` Tag's only). A number: a combo box deletes the item at INDEX (-1 all;
  0 may clear the edit field, else not); a text button (3.94) takes it as its colour, red + 256 × green +
  65536 × blue.
- 3 `index?: number` — A combo box: the 0-based place to insert at or delete (-1 the end / all). An
  image: magnification, 0 fits the button, 1 natural size, -1 one BMP pixel per screen pixel.

returns: `int` — 0 for an edit field; a combo box: the inserted item's index, or the number of
  items left after deleting.

## GetDlgText
status: checked

The text of a dialog item (edit field, button, combo box item).

- 0 `dlg: dialog` — The dialog.
- 1 `item: int` — The item number.
- 2 `index?: int` — A combo box: the 0-based item of its list.

returns: `string` — The text.

## SetCheck
status: checked

Checks or unchecks a check box, selects a radio button, chooses a combo box item, or (outside a
modal wait, since 3.95) presses a button.

- 0 `dlg: dialog` — The dialog.
- 1 `item: int` — The item number.
- 2 `on?: int` — 1 check, 0 uncheck (radio buttons are always checked); a combo box: the 0-based
  item to choose.

returns: `int` — 0.

## GetCheck
status: checked

The state of a check box, radio button or button, or a combo box's chosen item.

- 0 `dlg: dialog` — The dialog.
- 1 `item: int` — The item number.

returns: `int` — 0 / 1, or the combo box's 0-based chosen item.

## var
status: checked

A global by name, by number, by id or by file: the variable itself (assignable) or the object.

- 0 `name: number | string` — A string: the global's name, any case (`var("pg1") := 11`). 0: how many
  globals (of TYPE) there are, without hidden or locked ones. n > 0: the n-th of those, in name
  order. -n: the n-th of all globals, hidden and locked too (Tag's own `clip`, `find...`). An
  object (`var(pg, "page")`) stops with `Object parameter invalid in command or function.`
  (TagXP, 2026-12-12).
- 1 `type?: "TEXT" | "PAGE" | "GVAR" | "DLOG" | "LIB" | ""` — Only a global of this kind ("" any).
- 2 `id?: int | string` since 3.95 — Only the global with this user id (0 any), or opened from this file
  (with its path: `var("", "", "c:/sefer/abc.i")`).

returns: `any` — The global (with 0: a count). None found: a null reference, which tests false;
  `addr` of it is a null pointer, and `close` of it closes nothing.

### Example
```tag-script
for i := 1 to var(0, "TEXT") do
    msg GetVarName(var(i, "TEXT"))
end for
```

## GetSel
status: code

The selection in a text window, or in a global string's window.

- 0 `in?: selection | string` — The text or global string; none: the active text window.

returns: `selection` — The selected range.

## GetKeyValue
status: checked

Looks a key up in a table held in a string variable (one `key value` per line) and returns its
value.

The key is compared with each line's first word, ignoring case and spaces around it; the value is
the rest of the line up to CR.

- 0 `table: var string` — The table: a string variable (a literal or `range()` is `Command or
  function expects variable, not value.`).
- 1 `key: string` — The key (with three arguments: a cell name, which isn't used).
- 2 `key2?: string` — The key, when three arguments are given.

returns: `string` — The value; "" when the key isn't there.

### Notes
- In an element of a string array the value comes out cut short (a quirk of Tag's): copy the
  element to a plain string variable first.

## cd
status: checked

Changes the current folder. A missing folder shows `Cannot change directory.`, stops the script,
and `fail()` is 1.

- 0 `dir: string` — The folder (REQUIRED).
- 1 `init?` — Reads TAG.INI again: Tag's, then the new folder's (menus, keys, defaults).

## IsGlobal
status: checked

Whether a global with this name exists (Tag's own `clip` and the dotted texts too).

- 0 `name: string` — The name, any case.

returns: `boolean` — 1 if it exists.

## asc
status: checked

The character code of the first character of a string or selection.

- 0 `s: string | selection` — The string or selection.

returns: `int` — 0-255; 0 for an empty string or a SELECT never set.

## depth
status: checked

The depth, in pt, of the lines of a selection in a text, as Tag lays them out (leading, space
before and after paragraphs, added leads), counted from the start of its first line.

- 0 `sel: selection` — The range of a text. An empty or invalid range, or a string, gives 0.
- 1 `columns?: boolean` — Non-zero: a paragraph of n columns counts 1/n.

returns: `real` — The depth in pt.

## LineCount
status: checked

The number of lines in a string or selection.

- 0 `sel: selection` — A string variable, selection or text (`LineCount("ab")` with a literal is
  `String parameter invalid`).

returns: `int` — The number of lines: "a\rb\rc" has 3, "a\rb\r" 2.

## find
status: checked

Searches a string or text and returns what it found, with options for wildcards, case, nikud,
whitespace, whole words and (in texts) attributes.

- 0 `pattern: string | selection` — What to look for (at most 300 characters). A selection of a text
  carries its attributes for the attribute options.
- 1 `options?: int | string` — Letters: `*` wildcards (`? * [] <> {} # _ % |`), `c` ignore case in
  English, `n` ignore nikud and dagesh, `s` runs of spaces / tabs / line ends as one, `w` whole
  words, `r` search backwards, `t` DOS Hebrew as ISO, `o` FindOptions' extra definitions (3.96); in texts
  `F` font, `S` style, `Z` size, `X` stretch, `/` slant, `A` letter space (these need `E` and / or
  `H`), `D` leading, `U` elevation, `L` language, `K` fixed spaces and rules, `C` codes. Or a
  number of bits.
- 2 `in?: selection` — The string variable, text or range to search; none: the active text window,
  from the caret (the match is then selected there).

returns: `selection` — The match (with `_` markers, the part between them); not found: the empty
  selection (0, -1), which tests false.

### Example
```tag-script
select m
m := find("{<0-9>}", "*", s)
if m then n := m
```

## replace
status: checked

Replaces every match of a pattern in a string or text; returns how many.

Options as for `find`, plus `e` (exact: the replacement keeps its own attributes). TagXP doesn't
replace in strings; 3.99 does.

- 0 `pattern: string | selection` — What to look for.
- 1 `with: string | selection` — The replacement (with `*`, `\c` escapes a character).
- 2 `options?: int | string` — As for `find`.
- 3 `in?: selection` — The string variable, text or range; none: the active text window, from the
  caret.

returns: `int` — The number of replacements.

## FindTag
status: checked

Finds the first tag of a kind (style code, note link, chapter, leader, drop cap, …) in a text.

- 0 `kind: string` — The kind; three letters are enough, any case: "CODE", "CHAPTER", "NOTE", "X",
  "Y", "LEADER", "CLEADER", "BORDER", "BOX", "REM", "GRAPHIC", "DROP", and in 3.99 "ASSIGN",
  "PARA", "LINE". An unknown kind stops with `Invalid tag type ...`.
- 1 `index?: int | string` — Only tags with this index (-1 any): a code's two-letter name read as a
  number, a note's or chapter's number; a string (3.99) for ASSIGN / PARA / LINE.
- 2 `table?: int` — Only tags of this table (-1 any).
- 3 `in?: selection` — The range of a text; none: the active text's selection (from a caret to the
  end). A string is an error.

returns: `selection` — The tag (one character), or (0, -1) if there is none: test the selection
  or its `end`, not its `start`.

## rFindTag
status: checked

As `FindTag`, searching backwards: the last tag of the kind in the range.

- 0 `kind: string` — The kind, as for `FindTag`.
- 1 `index?: int | string` — Only this index (-1 any).
- 2 `table?: int` — Only this table (-1 any).
- 3 `in?: selection` — The range of a text; none: from the start up to the active text's caret.

returns: `selection` — The tag, or (0, -1).

## GetTagIndex
status: checked

The index of the tag at a position: a code's name as a number, a note's or chapter's number, a drop
cap's lines.

- 0 `at?: selection` — The position (the selection's start); none: the active text's.

returns: `int | string` — The index; -1 if no tag starts there; 0 for column markers, borders, text
  boxes; a string for REM, and 3.99's ASSIGN / PARA / LINE.

## GetTagTable
status: checked

The table of the tag at a position.

- 0 `at?: selection` — The position; none: the active text's.

returns: `int | string` — The table; -1 if no tag starts there; a string for 3.99's ASSIGN / PARA /
  LINE.

## AddLead
status: code

Adds leading between lines of a block pasted on a preview page.

- 0 `amount: number` — The leading to add (REQUIRED).
- 1 `id: int` — The pasted block's id; negative: its sequence number (REQUIRED).
- 2 `ln?: (...line: int)` — Which lines of the block; none: all.
- 3 `pg?: page` — The page; none: the active one.

## StartPara
status: checked

The position of the start of the paragraph holding a position.

- 0 `pos?: int` — The position; none: the selection start of the active text.
- 1 `in?: text` — The text; none: the active text window, whose caret moves to the result.

returns: `int` — The paragraph's start.

## NextPara
status: checked

The position of the start of the next paragraph.

- 0 `pos?: int` — The position; none: the selection start of the active text.
- 1 `in?: text` — The text; none: the active text window, whose caret moves to the result.

returns: `int` — The next paragraph's start.

## FindBreak
status: code

Finds where a page should break, as automatic pagination does: lays out a range up to a depth and
reports the page it chose.

- 0 `sel: var selection` — In: the range to paginate. Out: the page FindBreak chose.
- 1 `depth: var (real | real[])` — In: the page depth. Out: a variable gets the natural depth; an
  array gets natural, achieved, minimum and maximum depth.
- 2 `addlead?: var real[]` — In: its first element is the column indent. Out: leading to add to each
  line (as `paste` ADDLEAD).
- 3 `newcol?: var real[]` — Out: the columns' coordinates; with -1 in its first element, column
  markers (as `paste` NEWCOL).
- 4 `penalty?: out real` — Out: the sum of penalties.

returns: `int` — The position after the break; -1 if none was found.

## GetPage
status: checked

The page number of the page holding a position.

- 0 `at?: selection` — The position (the selection's start); none: the active text's.

returns: `int` — The page number; -1 on the last page (after the last page break), so a text
  without page breaks gives -1.

## GetAttr
status: checked

An attribute of the character at a position (font, size, leading, line length, …), a paragraph
attribute, or the style code it comes from.

- 0 `what: int | string` — The attribute, by name (any case) or number. Per the character's
  language: "ft" (22), "style" (23), "sz" (24), "xs" (25), "sl" (26), "add" (27), "symset" (56, 3.98, a
  string). Hebrew: "ftH" (0), "styleH" (1), "szH" (2), "xsH" (3), "slH" (4), "addH" (5), "symsetH"
  (54). English: "ftE" (6) … "addE" (11), "symsetE" (55). Others: "sp" / "ws" (12 / 46), "wsMin"
  (47), "wsMax" (48), "ls" (13), "ld" (14), "sup" (15), "lang" (16), "ll" (17), "il" (18), "ir"
  (19), "just" (20), "fx" (21). Paragraph: "sbp" (28), "sbpMin", "sbpMax", "sbpStep" (31), "sap"
  (32) … "sapStep" (35), "sip" (36), "nbs" (37), "nbe" (38), "col" (39), "quad" (40: 0 none, 1 QF,
  2 QL, 3 QR, 4 QC); 0 / 1: "ksb" (41), "side" (42), "hebp" (43), "bbp" (49), "bap" (50), "nbp"
  (51), "nap" (52), "nip" (53). Defaults: "defLang" (44), "defLL" (45).
- 1 `at?: selection` — The position (the selection's start; a TEXT is position 0); none: the
  active text's. For one character use `range(p, p + 1, t)`.
- 2 `code?: int` — Non-zero: return the style code the attribute comes from ("" if none).

returns: `real | string` — The value (sizes in pt), a symbol set's name, or with CODE the code's
  name.

## GetPasteInfo
status: code

Information about what is pasted on a preview page: its size, lines of a block, the last mouse
click, the selected blocks, block ids.

- 0 `what: int | string` — "size" (0): arg 1 gets the page's width and height; returns the number
  of blocks. "x" (1), "y" (2), "ll" (3), "ld" (4): arg 1 gets each line's x (from the page's left),
  y (from its top), length without indents, or leading; returns the block's number of lines.
  "mouse" (5): arg 1 gets the click's x, y, line number (0 none), the line's x and y, cursor shape
  (0 cross-hair, 1 arrow), double-click, keys (1 Ctrl, 2 Shift); returns the id of the block
  clicked (0 none). "selection" (6): a BOOLEAN array gets the selected blocks; returns the number of
  blocks. "id" (7): ID < 0 returns the id of that sequence number; else a BOOLEAN array gets the
  blocks with that id, returned as their count.
- 1 `result?: out (real[] | boolean[])` — The array that receives the values (a BOOLEAN array, up to
  256, for "selection" and "id").
- 2 `id?: int` — The block's id; negative: its sequence number.
- 3 `pg?: page` — The page; none: the active one.

returns: `int` — As described for WHAT.

## ActiveText
status: checked

The text of the active text window: the text window that last had the focus, also while a script
or dialog window is active.

returns: `text | null` — The TEXT object; a null object when there is none (`if not ActiveText()`).

## IsFile
status: checked

Whether a file or folder exists, or the clipboard holds a format.

- 0 `name: string` — The file name (absolute, or from the current folder; a folder counts; no
  wildcards). `//name` is in Tag's folder only. Since 3.98, "cb:" / "cb:text", "cb:rtf", "cb:uni" /
  "cb:unicode", "cb:bmp", or "cb:13": whether the clipboard has that format.
- 1 `where?: 0 | 1 | 2` — 0 the current folder; 1 also Tag's folder and PATH; 2 Tag's folder only.

returns: `boolean` — 1 if it exists.

## lock
status: code

Locks a global so it can't be closed (or replaced by a `global` of the same name), or locks all
globals of some kinds.

- 0 `what?: var (number | string | object)` — The global.
- 1 `all?: (...kind: "TEXT" | "GVAR" | "PAGE" | "DLOG" | "LIB")` — Every global of these kinds.

## unlock
status: code

Unlocks a global locked by `lock`. Tag's own `clip` stays locked.

- 0 `what?: var (number | string | object)` — The global.
- 1 `all?: (...kind: "TEXT" | "GVAR" | "PAGE" | "DLOG" | "LIB")` — Every global of these kinds.

## GetFileString
status: checked

Reads a value from an INI file (`[section]`, `key=value` lines), as Windows' GetPrivateProfileString
does.

- 0 `section: string` — The section, without brackets.
- 1 `key: string | int` — The key's name. Since 3.96, a number n: the n-th key's name (from 1; "" past the end);
  0: how many keys the section has.
- 2 `file: string` — The INI file: the current folder, then Tag's folder, then PATH; `//name` Tag's
  folder.

returns: `string | int` — The value ("" for a missing key, section or file); with key 0 an INT.

### Example
```tag-script
lang := GetFileString("DEFAULTS", "LANG", "tag.ini")
```

## SetFileString
status: checked

Writes a value to an INI file, or deletes a key or a section.

- 0 `section: string` — The section, without brackets.
- 1 `key: string | int` — The key's name; a number deletes the whole section.
- 2 `value: string | int` — The value; a number deletes the key's line; "" leaves the key with no
  value.
- 3 `file: string` — The INI file (looked for as in `GetFileString`).

returns: `boolean` — 1 if it worked.

## SetRuler
status: code

Sets or clears a ruler mark (the text's direction from that line on) at the start of a line.

- 0 `sel?: selection` — Where: the line of its start; none: the active text's selection.
- 1 `eng?` — Left to right (wins over HEB).
- 2 `heb?` — Right to left.
- 3 `clear?` — Deletes the mark (a range: every mark in it).

## GetVarName
status: checked

The name of a global variable or object, as it was declared.

- 0 `v: var (number | string | object)` — The global (`GetVarName(var(i))`). A value
  (`GetVarName(5)`) is `Command or function expects variable, not value.`

returns: `string` — The name; "" for a local variable or a null reference.

## GetSystemMetrics
status: code

A size of the screen or of Windows' window parts, the menus' language, or a few facts about Tag.

- 0 `what: "XSCREEN" | "YSCREEN" | "XMDI" | "YMDI" | "XVSCROLL" | "YHSCROLL" | "YCAPTION" | "YMENU" | "XBORDER" | "YBORDER" | "XDLGFRAME" | "YDLGFRAME" | "XICON" | "YICON" | "XDLG" | "YDLG" | "LANG" | "STACKSIZE" | "EXIT"` —
  XSCREEN … YICON: pixels (screen, MDI area, scroll bars, caption, menu, borders, dialog frames,
  icons). XDLG / YDLG: the dialog base units (pixels = x × XDLG / 4, y × YDLG / 8). LANG: the menus'
  language, 0 English, 1 Hebrew. STACKSIZE: the script stack in use (keep it under 32K). EXIT: 1
  if the user is closing Tag (for an exit script).

returns: `int` — The value.

### Example
```tag-script
if GetSystemMetrics("LANG") = 1 then msg "שלום" heb
```

## OneStep
status: checked

Turns step mode (Tag's script debugger) on or off; returns whether it was on.

In step mode Tag stops before each built-in call, statement end and IF / FOR / WHILE / GOTO, shows
the step in the command line and waits for a key: Esc ends step mode, Pause / Ctrl+Break stops the
script, any other key runs the step.

- 0 `on?: boolean` — Non-zero turns it on, 0 off; none: only reads it.

returns: `boolean` — The flag before the call.

## ReplaceTag
status: checked

Renumbers or re-tables the small tags of a kind (style codes, chapters, notes) in a range; returns
how many changed.

- 0 `kind: string` — The tag kind: "CODE", "CH" (chapter), "NOTE", … (three letters are enough).
- 1 `a1: int` — Actions 1-3: table × 65536 + index of the tags to change; action 4: the table.
- 2 `a2: int` — The new value (see ACTION).
- 3 `action: 1 | 2 | 3 | 4` — 1: index a1 becomes a2; 2: every index gets + a2; 3: renumbered from
  a1's index in steps of a2; 4: table a1 becomes table a2. Only tags of the kind and table count;
  16-bit arithmetic.
- 4 `in?: selection` — The range (a caret: to the end of the text); none: the active text's.

returns: `int` — The number of tags changed; -1 for an invalid range.

### Example
```tag-script
n := ReplaceTag("no", 65536 * table + 64, 777, 1, t)
```

## GetStyleName
status: checked

The name of a text's style sheet.

- 0 `t: text` — The text.

returns: `string` — The style sheet's name (`DUGMA2.STY`); "" for a new text.

## tbx
status: checked

Inserts a column marker that moves to an X position (or back to the margin), replacing the range.

- 0 `sel?: selection` — Where (the range is replaced); none: the active text's selection, the caret
  after the marker.
- 1 `to?: number` — The indent (points; units welcome); none: back to the margin.
- 2 `type?: -1 | 0 | 1` — 0 back to the margin, 1 indent by TO (implied by TO), -1 insert nothing.
- 3 `align?: int` — Stored with the marker (for `tbxy`; no effect on X).
- 7 `inactive?` — An inactive marker.
- 8 `visible?` — A visible marker.
- 9 `soft?` — A soft tab.

## tby
status: checked

Inserts a column marker that moves to a Y position (depth), or back to the level of the last
`tbx` 0.

- 0 `sel?: selection` — Where (replaced); none: the active text's selection.
- 1 `to?: number` — The depth.
- 2 `type?: -1 | 0 | 1` — 0 back to the last margin level, 1 the depth TO (implied by TO), -1 insert
  nothing.
- 3 `align?: 0 | 1` — 0 relative to the leading, 1 to the baseline.
- 6 `baseline?` — The same as ALIGN 1.
- 7 `inactive?` — An inactive marker.
- 8 `visible?` — A visible marker.
- 9 `soft?` — A soft tab.

## tbxy
status: checked

Inserts one column marker that does both `tbx` and `tby`.

- 0 `sel?: selection` — Where (replaced); none: the active text's selection.
- 1 `to?: (x: number, y: number)` — The X and Y values.
- 2 `type?: (tx: -1 | 0 | 1, ty: -1 | 0 | 1)` — As `tbx`'s and `tby`'s TYPE; -1 leaves that half out.
- 3 `align?: (ax: int, ay: 0 | 1)` — ay as `tby`'s ALIGN.
- 7 `inactive?` — An inactive marker.
- 8 `visible?` — A visible marker.
- 9 `soft?` — A soft tab.

### Example
```tag-script
tbxy to 3cm, 2pc type 1, 1 align 0, 1
```

## xdist
status: checked

The horizontal distance in pt from a selection's start to its end on the start's line, as the line
is justified (or its natural width).

- 0 `sel: selection` — The range of a text (REQUIRED); an end past the line stops at the line's end.
- 1 `natural?: boolean` — Non-zero: the natural (unjustified) distance.

returns: `real` — The distance; 0 for an empty or reversed range.

## tightness
status: code

How tight the line at a position is set.

- 0 `sel: selection` — The position (the selection's start) (REQUIRED).

returns: `-2 | -1 | 0 | 1 | 2` — -2 underset, -1 loose, 0 perfect, 1 tight, 2 overset.

## clear
status: checked

Deletes tags and markers of some kinds in a range.

- 0 `sel?: selection` — The range; none: the active text's selection (a caret: to the end).
- 1 `tag?: (...kind: string)` — The kinds: "CODE", "CH", "NOTE", "X", "Y", "DROP", "LEADER",
  "CLEADER", "REM", "BORDER", "BOX", and 3.99's "ASSIGN", "PARA", "LINE". No TAG: nothing happens.
- 2 `index?: int | string` — Only tags with this index (a string: its first two characters, as a
  code's name).
- 3 `table?: int | string` — Only tags of this table.
- 10 `inactive?` — Only inactive tags.
- 11 `active?` — Only active tags.
- 12 `invisible?` — Only invisible tags.
- 13 `visible?` — Only visible tags.
- 14 `hard?` — Only hard tags (section-23 records; every small tag passes).
- 15 `soft?` — Only soft tags.

### Example
```tag-script
clear range(a, b, t) tag "code", "ch" index "65"
```

## SetProp
status: checked

Changes the flags (active, visible, hard / soft) of tags of some kinds in a range.

The tags are found whatever their flags; small tags take only ACTIVE / VISIBLE.

- 0 `sel?: selection` — The range; none: the active text's selection.
- 1 `tag?: (...kind: string)` — The kinds, as for `clear`.
- 2 `index?: int | string` — Only tags with this index.
- 3 `table?: int | string` — Only tags of this table.
- 10 `inactive?` — Makes them inactive.
- 11 `active?` — Makes them active.
- 12 `invisible?` — Makes them invisible.
- 13 `visible?` — Makes them visible.
- 14 `hard?` — Makes them hard.
- 15 `soft?` — Makes them soft.

### Example
```tag-script
SetProp range(a, b, t) tag "drop" inactive
```

## UpdateWindow
status: code

Redraws the windows of an object (after changes made while drawing was frozen).

- 0 `what?: var (number | string | object)` — The object.

## SetPenalty
status: code

Sets one of the penalties automatic pagination (`FindBreak`, `BreakPenalty`) weighs.

- 0 `kind: "NBS" | "NBE" | "NIP" | "NBP" | "NAP" | "ZL" | "EXCEED" | "BAD" | "UNDER" | "OVER" | "COL1" | "SENSE" | "SHRINK" | "STRETCH" | "FORCED"` —
  Any case. Breaks: NBS at a paragraph's start (default 1), NBE at its end (1), NIP inside it (10),
  NBP before it (10), NAP after it (10), ZL before a line with zero leading (10); EXCEED still
  deeper than the page after shrinking (10); BAD: a break whose penalties add up to BAD or more is
  never made (10); columns: UNDER shorter than the others (3), OVER longer (3), COL1 the first one
  shorter (3), SENSE one that shrinks while the page stretches (1); SHRINK / STRETCH over the whole
  page (1); FORCED a forced break (BBP, BAP, a change of columns, the end) pushed to the next page
  (1.25).
- 1 `amount: number` — The penalty (may have a fraction). Without it: `Not enough parameters.`

returns: `int` — 0.

### Example
```tag-script
? SetPenalty("NBE", 5)
```

## BreakPenalty
status: code

The penalty of breaking the page after the last line of a selection (NBS + NBE + NIP + NBP + NAP +
ZL).

- 0 `sel: selection` — The lines.
- 1 `each?: out (real | real[])` — Gets the penalty of breaking after each line.
- 2 `mask?: int` — Only these penalties: NBS 1, NBE 2, NIP 4, NBP 8, NAP 16, ZL 32.

returns: `real` — The penalty.

## import
status: checked

Imports a text file (plain, RTF, …) or the clipboard into a new `.I` file, or compiles a style sheet
into an open text (INTO). `fail()` is true when it failed.

The new `.I` isn't opened.

- 0 `file?: string` — The file to import; since 3.98, "cb:" / "cb:text", "cb:rtf", "cb:uni" read the clipboard.
- 1 `style?: string` — The style sheet (`.STY`) to use; with INTO, the one to compile into it.
- 2 `name?: string` — The text's internal name (at most 12 characters); none: from the file name.
- 3 `filename?: string` — The `.I` file to write (also `dosname`); none: the source's name + `.I`
  in the current folder.
- 4 `errorlog?: (...v: int | string)` — A string: a log file for the messages. A number (3.98): bits 1 no
  "Cannot open file" box (and most others), 2 no "not pure text" question, 4 style-sheet errors to
  the log. With 1 or 4, a failed import goes on with `fail()` true instead of stopping.
- 5 `nosubstitute?` — Ignores the style sheet's macros.
- 6 `keepempty?` — Keeps empty lines and paragraphs.
- 7 `quad?` — An empty line ends a paragraph.
- 8 `keepundefined?` — Keeps codes the style sheet doesn't define.
- 9 `eng?` — Left to right (without a style sheet; wins over HEB).
- 10 `heb?` — Right to left (without a style sheet).
- 11 `into?: text` — Compiles STYLE into this open text instead (the other arguments are ignored).
- 12 `delimit?: string` since 3.94 — The two code delimiter characters, without a style sheet (default "><"
  for Hebrew).
- 13 `nolang?` since 3.94 — Ignores language commands.
- 14 `translator?: (...t: string)` since 3.94 — The translator: "rtf", "einstein", "q-text" (a start is
  enough: "ein", "q"). 3.99: more values ("HEB=X.MAP") override a symbol set's import map.
- 15 `chain?: var (string | string[])` — Several files joined into one text: a string array (up to
  its first empty element) or (3.95) a string of names separated by line ends. FILE is then ignored.

### Example
```tag-script
import "chap1.txt" style "BOOK.STY" filename "CHAP1.I" errorlog 7
import style "BOOK.STY" into t^
```

## GetRegistration
status: checked

Tag's registration number, or the IDs of its HASP plug.

- 0 `which?: 0 | 1 | 2` — 0 the registration number, 1 the first HASP ID, 2 the second.

returns: `int` — The number.

## BreakHandler
status: checked

Sets the script to run when the user presses Pause or Ctrl+Break while a script runs (instead of
stopping it), and after `exit`. Without arguments it clears the handler.

- 0 `prog?: string | lib` — A LIB object (its module variables last between calls), or source code
  (at most 256 bytes, with a FUNC).
- 1 `file?: string` — A .PRG / .LIB file, loaded at each call.
- 2 `func?: int | string` — The function: its name, or number (default 0).

### Example
```tag-script
BreakHandler printpg func "bh"
```

## stylemask
status: code

Sets weight, italic, underline and colour independently of the style number.

- 0 `sel?: selection` — The range; none: the active text's selection.
- 1 `wt?: int` — Weight 1-8: 3 light, 4 normal, 7 bold.
- 2 `it?: 0 | 1` — Italic.
- 3 `un?: 0 | 1` — Underline.
- 4 `clr?: int` — Colour as three octal-like digits red, green, blue: 000 black … 777 white.

## LibFunc
status: checked

A pointer to a function of a library (LIB) object, to call as `LibFunc(L, "name")^(args)`.

- 0 `lib: lib` — The library. Not a LIB: `Parameter must be a compiled program.`
- 1 `func?: int | string` — The function's name (any case) or number from 0; none: the first.
- 2 `quiet?: boolean` since 3.97 — Non-zero: a missing function gives a null pointer instead of the box
  `Called function 'x' does not exist.`

returns: `pointer` — The function.

### Example
```tag-script
LibFunc(tools, "Format")^(t, 12)
```

## exit
status: checked

Ends the script, optionally with a message; then runs the break handler if one is set.

- 0 `message?: number | string` — A message to show first.
- 1 `heb?` — A Hebrew (right-to-left) box.

## exec
status: checked

Starts another program (Windows' WinExec).

- 0 `command: string` — The command line (at most 79 characters).

returns: `boolean` — 1 if it started.

## wait
status: checked

Waits for a mouse or keyboard event; returns which one.

- 0 `mask: int` — The events to wait for: 2 left button down, 4 left up, 8 right down, 16 right
  up, 32 mouse move, 64 key down, 128 key up; plus 1 to eat the event (else it goes on to its
  window). No event bit: returns 0 at once.
- 1 `w?: out number` — Gets the message's wParam (the key's code).
- 2 `l?: out number` — Gets the message's lParam (an INT signed, a REAL unsigned).

returns: `int` — The bit of the event that came.

## GetFileName
status: checked

The file a global object was opened from.

- 0 `obj: var (number | string | object)` — The global.
- 1 `delimiter?: string` since 3.97 — Its first character replaces each `\` (e.g. "/").

returns: `string` — The path (up to 144 characters); "" for a global variable or a LIB made by
  `compile ... to`.

## ActivePage
status: code

The page of the active preview window.

returns: `page | null` — The PAGE object; a null object when there is none.

## GetDate
status: checked

Today's date.

- 0 `day?: out int` — Gets the day of the month, 1-31.
- 1 `month?: out int` — Gets the month, 1-12.
- 2 `year?: out int` — Gets the year.
- 3 `weekday?: out int` — Gets the day of the week, Sunday = 1.

returns: `int` — The day of the year, 1-366.

## GetTime
status: code

The current time.

- 0 `sec?: out int` — Gets the seconds, 0-59.
- 1 `min?: out int` — Gets the minutes, 0-59.
- 2 `hour?: out int` — Gets the hour, 0-23.
- 3 `ms?: out int` since 3.99 — Gets the milliseconds since Windows started (`GetTime(a, a, a, a)` for only
  that).

returns: `int` — Seconds since 1 January 1970.

## TextBox
status: code

Inserts a text box tag (or a chain of linked boxes) in a text, or puts a text box on a page.

- 0 `at?: selection | page` — Where: a range of a text or a page; none: the active text's
  selection.
- 1 `box: var real[]` — A REAL array (REQUIRED): x, y (for paste), the box's maximum width, then
  triplets (vertical distance, left indent, right indent) ending with a distance of 0.
- 2 `id?: int` — On a page: the box's id.
- 3 `heb?: boolean` — On a page: x measured from the right.
- 4 `xgrid?: number` — Horizontal grid step.
- 5 `ygrid?: number` — Vertical grid step.
- 6 `lindent?: var real[]` — Indents from the left.
- 7 `rindent?: var real[]` — Indents from the right.
- 8 `colindent?: var real[]` — Column indents for FindBreak: element 0 for `col 2`, 1 for `col 3`,
  2 for `col 4`; one element for all.
- 9 `format?: int` — Format number, 0-7.
- 13 `flags?: int` — Bits: 1 use FindBreak, 2 no vertical justification, 32 inactive, 64 visible,
  128 soft.

## GetTextBox
status: code

Reads a text box's settings from a text, a page, or the last frame event.

- 0 `from?: int | selection | page` — A text's range; a page (with ID); 0: the last frame event
  (FrameHandler); none: the active text's selection.
- 1 `box?: out real[]` — Gets the box array (as `TextBox` BOX).
- 2 `id?: var int` — With a page: which box (in); with 0: gets its id.
- 3 `heb?: out int` — Gets HEB.
- 4 `xgrid?: out real` — Gets XGRID.
- 5 `ygrid?: out real` — Gets YGRID.
- 6 `lindent?: out real[]` — Gets LINDENT.
- 7 `rindent?: out real[]` — Gets RINDENT.
- 8 `colindent?: out real[]` — Gets COLINDENT.
- 9 `format?: out int` — Gets FORMAT.
- 13 `flags?: out int` — Gets FLAGS.
- 14 `pg?: out pointer<page>` — With 0: gets the page.
- 15 `elements?: out int[]` — Gets the number of boxes, then the number of elements of each.

## FrameHandler
status: code

Sets the script Tag runs after a frame (text box) on a preview is resized or moved. Without
arguments it clears it.

- 0 `prog?: string | lib` — A LIB object or source code.
- 1 `file?: string` — A .PRG / .LIB file.
- 2 `func?: int | string` — The function: its name, or number (default 0).

## ClickHandler
status: checked

Sets the script Tag runs when the user clicks on a preview page; it reads the click with
`GetPasteInfo("mouse", a)`. Without arguments it clears it.

- 0 `prog?: string | lib` — A LIB object or source code.
- 1 `file?: string` — A .PRG / .LIB file.
- 2 `func?: int | string` — The function: its name, or number (default 0).
- 3 `double?` — Only double clicks call it (at once).
- 4 `wait?: int` since 3.97 — Milliseconds (0-900) to wait before calling it for a single click, to tell it
  from a double one (the handler checks element 6 of the mouse array); 250 works well.

### Example
```tag-script
ClickHandler breakpg func "c_handler" double
```

## PageChange
status: code

Changes elements of a preview page: moves, rotates, deletes, copies, pastes, restacks or re-ids
them, or sets the page's size.

The elements are chosen by ID, LIST or ALL; with none of these, the ones the user selected.

- 0 `pg?: page` — The page; none: the active one.
- 1 `id?: (...id: int)` — Elements by id; negative: by paste order.
- 2 `list?: var int[]` — An INT array of ids, ended by 0.
- 3 `all?` — Every element.
- 4 `setsel?` — Selects the chosen elements.
- 5 `size?: (width: number, height?: number)` — The page's size.
- 6 `move?: (dx: number, dy?: number)` — Moves them by this much.
- 7 `moveto?: (x: number, y?: number)` — Moves them to here.
- 8 `rotate?: (degrees: number, x?: number, y?: number)` — Turns them by this much, around (x, y)
  (none: the same axis).
- 9 `angle?: (degrees: number, x?: number, y?: number)` — Sets their angle.
- 10 `delete?` — Deletes them.
- 11 `copy?` — Copies them to the clipboard (with DELETE: cut).
- 12 `paste?` — Pastes the clipboard; an element with an id already on the page replaces it.
- 13 `level?: int` — Their place in the stack: 1 the bottom, a large number the top.
- 14 `cursor?: 0 | 1` — 0 cross-hair (select text), 1 arrow (select frames).
- 15 `new_id?: int` since 3.94 — Gives them this id (no effect if it is taken, unless 0).

### Example
```tag-script
PageChange p^ id 3, 4 level 1000
```

## graphic
status: code

Inserts a picture (BMP) into a text, inline, or onto a preview page.

- 0 `at?: selection | page` — A text's position or a page.
- 1 `file?: string` — The BMP file (no path: the current folder).
- 2 `res?: (x: number, y?: number)` — Resolution in dpi (one value for both); 0 or none: the file's.
- 3 `bounds?: (x: number, y: number, width: number, height: number)` — The space it takes. In a text:
  the width it takes in the line and the height, regardless of cropping; x moves it right, y up
  from the baseline (to the top, or with BOTTOM to the bottom). On a page: where it goes.
- 4 `heb?: boolean` — On a page: x from the right.
- 5 `id?: int` — On a page: its id.
- 6 `offset?: (x: number, y: number)` — Moves the picture within its bounds (in a text, y moves it
  up without changing the line spacing).
- 7 `crop?: (x: number, y: number, width: number, height: number)` — The part of the picture shown,
  from its top-left corner.
- 8 `bottom?: boolean` — BOUNDS' y is to the picture's bottom.

## ObjectChanged
status: code

Whether a global object was changed since it was saved, or marks it changed / unchanged.

- 0 `obj: var (number | string | selection | pointer | object)` — The object.
- 1 `set?: 0 | 1` — 0 marks it unchanged, 1 changed.

returns: `boolean` — 1 if changed (a new object isn't "changed").

## sqrt
status: code

The square root of a number.

- 0 `x: number` — The number (`sqrt("4")` is `String parameter invalid`).

returns: `real` — The root; -1 for a negative number.

## GetNoteModulus
status: checked

The divisor that splits a note link's index into note number and page part, for a reference
table, from the text's style sheet.

- 0 `table: int` — The reference table.
- 1 `in?: text | selection` — The text; none: the active one.

returns: `int` — The divisor (32 unless the style sheet sets it).

## GetProp
status: checked

A property of the tag, fixed space, rule or added leading at a position.

- 0 `key: "TYPE" | "ACTIVE" | "VISIBLE" | "SOFT" | "WIDTH" | "HEIGHT" | "GRAY" | "LEADER"` — Its
  first two letters, any case. TYPE: "CODE", "X", "Y", "DROP", "LEADER", "CLEADER", "RULE", "KERN",
  "ALD", "PLD", "CHAPTER", "NOTE", "REMARK", "BORDER", "BOX", "GRAPHIC", "ASSIGN", "PARA", "LINE"
  or a `?` wildcard kind, else "". ACTIVE / VISIBLE / SOFT: 0 / 1, -1 if not a tag. WIDTH: a kern's
  or leader's width in ems, a rule's in pt. HEIGHT: a rule's or leader line's weight, an added
  leading, in pt. GRAY: a rule's, 0-1. LEADER: the leader's character (32 space, 46 dots, 13 a
  line), else -1.
- 1 `at?: selection` — The position; none: the active text's.

returns: `string | number` — As described for KEY.

## SetDlgScript
status: checked

Sets the one-line script a dialog item runs on an event (click, text change, combo choice, list
drop, focus).

- 0 `dlg: dialog` — The dialog.
- 1 `item: int` — The item number.
- 2 `script: string` — A one-line script (at most 99 bytes); "" deletes it. It replaces an earlier
  one for the same event.
- 3 `event?: "DROP" | "FOCUS" | "NOFOCUS"` — Any case. None: the item's own event (a button or check
  box clicked, an edit's text changed, a combo item chosen). Any other value, "" too, is an error.

returns: `int` — 0.

### Example
```tag-script
? SetDlgScript(var("d"), 4, "msg 1", "FOCUS")
```

## DlgEnable
status: checked

Enables or disables a dialog item.

- 0 `dlg: dialog` — The dialog.
- 1 `item: int` — The item number.
- 2 `on?: boolean` — 0 disables; none or 1 enables.

returns: `boolean` — 1 if the dialog's window has that item.

## SetDlgFocus
status: checked

Moves the focus to a dialog item, and selects text in an edit field.

- 0 `dlg: dialog` — The dialog.
- 1 `item: int` — The item number (0 the dialog itself).
- 2 `start?: int` since 3.96 — An edit field: the selection's start.
- 3 `end?: int` since 3.96 — Its end (none: = start; `0, -1` selects all).

returns: `boolean` — 1 if the item exists. Its FOCUS / NOFOCUS scripts have run by then.

## GetDlgFocus
status: checked

Which dialog item has the focus, and the selection in it.

- 0 `dlg: dialog` — The dialog.
- 1 `start?: out (int | int[])` since 3.97 — Gets an edit field's selection start (-1 for other items); an
  array gets start and end.
- 2 `end?: out int` since 3.97 — Gets its end.

returns: `int` — The item; 0 without a window.

## DlgHit
status: checked

The item of the last dialog event (a click, a text change, a focus change), or its dialog.

- 0 `what?: 0 | 1` — 0 or none: the item; 1: the dialog object.

returns: `int | dialog` — The item (0 none; the X and Esc give 2), or the dialog (a null object if
  none). It goes back to 0 after any `msg` or error box.

## GetWindowPos
status: checked

The state, position and size of an object's window.

- 0 `obj: var (number | string | object)` — The text, page, dialog or global string (a variable, not
  a constant).
- 1 `left?: out (int | number[])` — Gets the left edge (from the MDI area); an array gets up to six
  values: left, top, width, height, focus, exposed.
- 2 `top?: out int` — Gets the top edge.
- 3 `width?: out int` — Gets the outer width.
- 4 `height?: out int` — Gets the outer height.
- 5 `focus?: out int` since 3.94 — Gets 1 if it has the focus.
- 6 `exposed?: out int` since 3.98 — Gets 1 if any of it can be seen.

returns: `0 | 1 | 2 | 3` — 0 no window (or hidden), 1 minimized, 2 normal, 3 maximized.

### Example
```tag-script
int r[6]
if GetWindowPos(t, r) = 2 then msg r[0]
```

## GetTagDir
status: code

Tag's folder.

returns: `string` — The folder, ending with `\`.

## border
status: checked

Inserts a border (frame) around text, at a position of a text, or changes an existing one.

- 0 `sel?: selection` — Where: the border goes at its start (before a border already there); none:
  the active text's selection.
- 1 `fit?: (mode: 0 | 1 | 2, left?: number, right?: number, top?: number, bottom?: number)` — Fits
  the border to the selected text: 0 no, 1 the first line's leading as the top margin, 2 (3.97) the
  top at the baseline; then (3.97) margins to add on each side. SIZE overrides the fitted size.
- 2 `type?: (shape: 1 | 2 | 3 | 4, ...desc: string)` — 1 square corners, 2 round, 3 ellipse, 4
  scalloped (3.97); then (3.99) "key=value" strings: "HIDE=LRTBC" leaves out sides (left, right, top, bottom, C
  doesn't close it). COMMAND.TXT dates the strings 3.98, but TagXP's COMMAND.DAT takes only a number.
- 3 `size?: (width: number, height?: number, solidW?: boolean, solidH?: boolean)` — Width
  (negative: 100 pt unless FIT) and height (negative: 20 pt unless FIT), and whether each isn't
  transparent.
- 4 `offset?: (x: number, y: number)` — Moves the border (ignored for a fitted size).
- 5 `pen?: (thickness: number, position?: 1 | 2 | 3)` — Line thickness (negative: 1 pt); position (3.97) 1
  inside, 2 on, 3 outside the border.
- 6 `penc?: (gray: int, g?: int, b?: int, dash?: 0 | 1 | 2)` — Line colour: one number a gray
  0-255, three red, green, blue 0-255 (negative: black); dash 1 dashes (8 pt, gaps 4), 2 dots.
- 7 `clr?: (gray: int, g?: int, b?: int)` — Fill colour, as PENC (negative: white; 256
  transparent, 3.97).
- 8 `hatch?: int` — Hatch pattern 1-6.
- 9 `s_clr?: (gray: int, g?: int, b?: int)` — Shadow colour (negative: no shadow; 255 white).
- 10 `s_hatch?: int` — Shadow hatch (0 none).
- 11 `s_offset?: (x: number, y: number)` — The shadow's offset (default 3 pt right, -3 pt down).
- 12 `corner?: (width: number, height: number)` — The rounded corners' ellipse (negative: 20 pt).
- 13 `bounds?: (width: number, height: number, y: number)` — Extra width and height, and a y offset
  (positive: down).
- 15 `change?` since 3.98 — Changes the border at the selection's start: only the given arguments change.

### Example
```tag-script
border fit 1, 10, 10, 0, 5 type 2 pen 0.5 clr 230
```

## GetBorder
status: checked

Reads the settings of the border at a position (the arguments `border` takes).

- 0 `sel?: selection` — The position; none: the active text's selection.
- 2 `type?: out (shape: int, desc?: string)` — Gets the shape (0 if no border there) and (3.99) the
  HIDE description.
- 3 `size?: out (width: real, height?: real, solidW?: int, solidH?: int)` — Gets SIZE (width and
  height into REAL variables).
- 4 `offset?: out (x: real, y?: real)` — Gets OFFSET.
- 5 `pen?: out (thickness: real, position?: int)` — Gets PEN.
- 6 `penc?: out (gray: int, g?: int, b?: int, dash?: int)` — Gets PENC (a gray: g and b are -1).
- 7 `clr?: out (gray: int, g?: int, b?: int)` — Gets CLR (white -1, -1, -1 or 255, -1, -1;
  transparent 256, -1, -1).
- 8 `hatch?: out int` — Gets HATCH (0 none).
- 9 `s_clr?: out (gray: int, g?: int, b?: int)` — Gets S_CLR (-1, -1, -1 no shadow).
- 10 `s_hatch?: out int` — Gets S_HATCH.
- 11 `s_offset?: out (x: real, y?: real)` — Gets S_OFFSET.
- 12 `corner?: out (width: real, height?: real)` — Gets CORNER (0, 0 if not rounded).
- 13 `bounds?: out (width: real, height?: real, y?: real)` — Gets BOUNDS.

## TagVersion
status: code
since: 3.8

Tag's version number.

- 0 `version: out (major: int, minor?: int)` — Gets the major and minor version (REQUIRED):
  `TagVersion v1, v2`.

## KeyDown
status: checked
since: 3.93

Whether a key or mouse button is down (or a lock key on), as Tag's windows see it.

- 0 `key: int | string` — A virtual-key code 0-255, or a name, any case: "LBUTTON", "MBUTTON",
  "RBUTTON", "ENTER", "SHIFT", "CTRL", "ALT", "CAPS", "ESC", "PGUP", "PGDN", "END", "HOME", "LEFT",
  "UP", "RIGHT", "DOWN", "INS", "DEL", "NUM", "SCROLL", "LSHIFT", "RSHIFT", "LCTRL", "RCTRL",
  "LALT", "RALT", "/", "*", "-", "+", "F1"-"F24", "0"-"9", "A"-"Z".

returns: `boolean` — 1 if down (CAPS, NUM, SCROLL: if on); 0 while no Tag window is active.

## GetPrinterInfo
status: checked
since: 3.93

Information about the current printer or a named one: paper sizes, paper names, resolutions, bins.

For a list, pass a plain variable first to get the count, then an array of that size + 1.

- 0 `device?: string` — The printer's name; none or "": the current one. An unknown name sets
  ERROR and describes the current one.
- 1 `current?: out string[]` — A string array (up to 3) gets the current printer's name, driver and
  port.
- 2 `error?: out int` — 0 a valid printer, 1 not.
- 3 `type?: out int` — 0 a Windows driver, 1 a Tag driver.
- 4 `size?: out ((width: number, height: number) | number[])` — The paper's width and height in pt
  (two variables or an array).
- 5 `sizes?: out (int | number[])` — A 2-D array gets [0,0] the count, then [i,0] width, [i,1]
  height; a variable gets the count.
- 6 `paper?: out (int | string)` — The paper: its name (string variable) or Windows constant.
- 7 `papers?: out (int | int[] | string[])` — The papers: [0] the count, then names or constants.
- 8 `angle?: out int` — 1 portrait, 2 landscape (0 on failure).
- 9 `duplex?: out int` — 1 one side, 2 duplex, 3 duplex turned 180° (0 not supported).
- 10 `scale?: out int` — Scale, 100 = 100% (0 not supported).
- 11 `dpi?: out int` — Resolution.
- 12 `dpis?: out (int | int[])` — The resolutions: [0] the count, then each.
- 13 `bin?: out (int | string)` — The default paper bin: its name or constant.
- 14 `bins?: out (int | int[] | string[])` — The bins: [0] the count, then names or constants.

### Example
```tag-script
int n
GetPrinterInfo papers n
global string "papers" dim n + 1
GetPrinterInfo papers papers
```

## FillArray
status: checked
since: 3.93

Fills an array, or part of it, with one value.

- 0 `array: var (number | string)[]` — The array (a whole array; an element is `Invalid array
  variable.`).
- 1 `value: number | string` — The value: a string for a string array, a number for a numeric one
  (converted as in an assignment).
- 2 `count?: int` — How many positions; none: to the end; 0 or less: none.
- 3 `i1?: int` — The first index to start at.
- 4 `i2?: int` — The second index.
- 5 `i3?: int` — The third index.

returns: `int` — 0.

### Example
```tag-script
? FillArray(x, 5, 3, 2, 1)   ; 3 positions from x[2, 1]
```

## CopyArray
status: checked
since: 3.94

Copies positions from one array to another (or within one), converting between numeric types.

- 0 `src: var (number | string)[]` — The source array.
- 1 `dst: var (number | string)[]` — The destination (a string array only from a string array).
- 2 `si?: var int[]` — An INT array of the source's start indexes.
- 3 `di?: var int[]` — An INT array of the destination's start indexes.
- 4 `count?: int` — At most this many positions; none: as many as fit in both.

returns: `int` — 0.

### Example
```tag-script
int x[6], i[1]
i[0] := 1
? CopyArray(x, x, i)   ; shifts x left by one
```

## GetViewSel
status: code
since: 3.94

The part of a text (or global string) that shows in its window.

- 0 `in?: string | selection` — The text or global string; none: the active text window.

returns: `selection` — The visible range; the empty selection if it has no window.

## OpenFileDlg
status: code
since: 3.95

Shows Windows' Open (or Save as) file box and returns the names the user chose.

- 0 `names?: out (string | string[])` — Gets the chosen names (no path), the last followed by an
  empty string; "" first if the user cancelled. None (3.98): no box; PATH gets the folder DIR names
  ("": Tag's working folder).
- 1 `dir?: string` — The folder to start in; none: the last one chosen; "": Tag's working folder.
- 2 `default?: string` — The file name or pattern to start with ("*.i"); none: the last extension.
- 3 `path?: out string` — Gets the chosen folder, with a final `\` ("" if cancelled).
- 4 `type?: 0 | 1 | 2 | 3` since 3.98 — 0 Open, 1 Save as, 2 choose files, 3 open a picture.
- 5 `no_error?` since 3.98 — No "File not found" / "File exists" boxes.

### Example
```tag-script
string f[50], dir
OpenFileDlg f dir "C:/SEFER" default "*.i" path dir
```

## GetShow
status: code
since: 3.95

Reads how a text window or preview is shown (the settings `show` makes).

- 0 `what: var (number | string | object)` — The text or page (REQUIRED).
- 1 `mode?: out ((...m: int) | int[])` — A text window's modes (as `show` MODE: 1 on, 0 off), into
  an array or a list of variables.
- 2 `scale?: out real` — The scale (a REAL variable).
- 3 `ruler_hebrew?: out int` — 0 or 1.
- 4 `bottom?: out (y: real, color?: int)` — A preview's bottom line: its depth and colour.
- 5 `grid?: out int` — A preview's grid, 0 / 1.
- 6 `frames?: out int` — A preview's frames, 0 / 1.

## GetGraphic
status: code
since: 3.96

Reads the settings of a picture in a text or on a page (the arguments `graphic` takes).

- 0 `at?: selection | page` — A text's position, or a page (with ID).
- 1 `type?: out int` — Gets 0 if not a picture, 1 BMP.
- 2 `file?: out string` — Gets the file name.
- 3 `res?: out ((x: real, y?: real) | real[])` — Gets the resolution.
- 4 `bounds?: out ((x: real, y: real, width: real, height: real) | real[])` — Gets BOUNDS.
- 5 `id?: int` — On a page: which picture (its paste id).
- 6 `offset?: out ((x: real, y: real) | real[])` — Gets OFFSET.
- 7 `crop?: out ((x: real, y: real, width: real, height: real) | real[])` — Gets CROP.
- 8 `heb?: int` — As for `graphic`.
- 9 `bottom?: int` — As for `graphic`.

## GetTbxy
status: checked
since: 3.96

Reads the column marker exactly at a position (the arguments `tbx` / `tby` / `tbxy` take).

- 0 `sel?: selection` — The position (its start); none: the active text's.
- 1 `to?: out ((x: real, y?: real) | real[])` — Gets the X and Y values (only for type-1 items; else
  0).
- 2 `type?: out ((tx: int, ty?: int) | int[])` — Gets the types; -1: no such item (no marker at
  all: only TYPE is written, -1, -1).
- 3 `align?: out ((ax: int, ay?: int) | int[])` — Gets the aligns.
- 7 `inactive?: out ((x: int, y?: int) | int[])` — Gets the INACTIVE flags.
- 8 `visible?: out ((x: int, y?: int) | int[])` — Gets the VISIBLE flags.
- 9 `soft?: out ((x: int, y?: int) | int[])` — Gets the SOFT flags.

## rdec
status: checked
since: 3.96

Rounds a number (or a number in a string) to some decimal places, as a string.

- 0 `x: number | string` — The number; a string that isn't a number comes back unchanged.
- 1 `places?: int` — Decimal places, 0-4; none or 0: a whole number.

returns: `string` — The rounded number, without trailing zeros (2.675 → "2.68").

## FindOptions
status: checked
since: 3.96

Adds definitions for `find` / `replace` with option `o`: characters standing for line, paragraph,
page and word boundaries, word-break characters, ignored characters, accents. They last for the
session.

- 0 `list: string` — `KEY=VALUE` items separated by spaces or line ends; keys any case. SPAGE, SPARA,
  SLINE, SWORD, EWORD = a character standing for that position (`spage=^`); BCHAR / ~BCHAR =
  characters to add to / remove from the word breaks (`bchar=0-9`); IGNORE / ~IGNORE characters
  skipped in the text; ACCENT / ~ACCENT the characters option `n` skips. "" resets everything.

returns: `int` — 0.

### Example
```tag-script
? FindOptions("spara=^ bchar=0-9")
m := find("^abc", "o", t)
```

## GetWCB
status: checked
since: 3.98

Reads the Windows clipboard.

- 0 `format?: string` — "text" (or "": CF_TEXT, Windows' ANSI bytes), "uni" / "unicode" (UTF-16
  bytes), "rtf", "bmp", or a format number ("13").
- 1 `start?: int` — The first byte to read (past the end: ""); -1: the size in bytes instead.
- 2 `count?: int` — How many bytes; none: 1; negative or past the end: to the end.

returns: `string | int` — The data (at most 65,535 bytes; "" if that format isn't there); with
  START -1 the size, an INT.

### Example
```tag-script
s := GetWCB("text", 0, -1)
```

## SetWCB
status: checked
since: 3.98

Writes to the Windows clipboard (text, Unicode, RTF), from a string or a file. `fail()` is true when
it failed.

- 0 `data?: string` — The data, or with FILE a file name.
- 1 `type?: string` — "text" (default), "uni" / "unicode", "rtf"; a `+` before it ("+rtf") keeps the
  clipboard's other formats.
- 2 `file?` — DATA is a file name (`//name` in Tag's folder): its bytes go as they are.
- 3 `error?: out int` — Gets 0 ok, 1 invalid format, 2 can't open the clipboard, 3 out of memory, 4
  can't write, 5 can't open the file.
- 4 `wait?` — Keeps the data in a buffer; the next SetWCB without WAIT puts it out with its own.
- 5 `clear_wait?` — Empties that buffer first.

### Example
```tag-script
SetWCB part1 wait
SetWCB part2 type "uni"
```

## RunInfo
status: checked
since: 3.98

About the library whose code is running: its file, folder or LIB name.

- 0 `key: "FILE" | "DIR" | "NAME"` — Any case (REQUIRED). FILE: its file, `/` for `\` ("" for
  `compile ... to`); DIR: that file's folder, with a final `/`; NAME: the LIB object's name ("" for
  `run file`). Any other key gives "".

returns: `string` — The answer.

### Example
```tag-script
open RunInfo("DIR") + "addon.ini"
```

## SetUndo
status: checked
since: 3.98

Sets how script edits of a text are recorded for Edit › Undo: none, the next one, or all.

With undo on, each assignment into the text (`range(s, e, t) := "..."`) is one undo step.

- 0 `t?: text` — The text; none: the active text.
- 1 `mode?: 0 | 1 | 2` — 0 no undo (the default for a text), 1 the next edit only, 2 every edit;
  none: only reads it.

returns: `int` — MODE as given (none: the current mode).

### Example
```tag-script
? SetUndo(ActiveText(), 1)
range(p, e) := s
```

## WindowGroup
status: code
since: 3.99

Groups windows (texts, pages) so they scroll together, and tiles them over Tag's window. Only in
3.99.

- 0 `windows: var (pointer<text | page> | pointer<text | page>[])` — Pointers to the texts and pages (REQUIRED): a list of
  pointer variables, or a pointer array.
- 1 `ungroup?` — Takes them out of their group (the other arguments are ignored).
- 2 `order?: -2 | -1 | 0 | 1 | 2` — 0 don't arrange (default); 1 top to bottom, -1 bottom to top, 2
  left to right, -2 right to left.
- 3 `fit?` — Tiles them over Tag's window in ORDER, equal sizes.
- 4 `fit2?: var number[]` — As FIT, with these shares (`x[0] := 1, x[1] := 2`: a third and two
  thirds).

### Example
```tag-script
pointer w[2]
w[0] := addr main, w[1] := addr notes
WindowGroup w order 1 fit2 r
```
