# Beyond the Vim Tutor

When I watch someone edit quickly, I pause before a change and ask **what chunk of code would I describe in one sentence?** “Replace the arguments” gives me a better starting point than counting how many times to press the arrow keys.

This is a four-week practice plan for C++ coursework. Everything can be read here. To try an exercise, copy the example into a scratch buffer, start in Normal mode and try it before opening the answer. Use `u` to undo one change and `Ctrl+r` to redo it. In examples, `<Esc>` and `<Enter>` each mean one key.

[Week 1](#week-1-edit-by-meaning) · [Week 2](#week-2-move-with-purpose) · [Week 3](#week-3-repeat-an-edit) · [Week 4](#week-4-work-across-files) · [Reading list](#reading-list)

## Week 1. Edit by meaning

Think **verb + target**. The verb `c` changes text and puts you in Insert mode. Swap it for `d` to delete or `y` to copy. The target can be a motion or a text object. A text object describes a unit like a word, quoted string or pair of parentheses.

| Target | Change | Delete | Copy |
| --- | --- | --- | --- |
| Inside a word | `ciw` | `diw` | `yiw` |
| Inside double quotes | `ci"` | `di"` | `yi"` |
| Inside parentheses | `ci(` | `di(` | `yi(` |
| Around parentheses, including both delimiters | `ca(` | `da(` | `ya(` |
| From here to the end of the line | `C` | `D` | `y$` |

**Exercise.** Start on the `a` in `salaire`. Replace both arguments with `employe` in one change. Then try the same edit starting on the `m` in `prime`.

```cpp
afficherBilan(salaire, prime);
```

<details>
<summary>Answer and why it works</summary>

Type `ci(employe<Esc>`. Read it as `c` + `i(` + the replacement. Both starting points give the same result because the parentheses define the target.

```cpp
afficherBilan(employe);
```

Undo and try `vi(` followed by `<Esc>` to preview the target. Compare with `va(`. This is a useful way to discover exactly what an unfamiliar text object includes.

</details>

**Move on when** you can edit the inside of a string without first moving to its opening quote.

## Week 2. Move with purpose

| Intent | Keys |
| --- | --- |
| Find the next or previous semicolon | `f;` / `F;` |
| Stop just before the next quote or just after the previous quote | `t"` / `T"` |
| Repeat a character motion or reverse it | `;` / `,` |
| Search forward or backward through the file | `/prime<Enter>` / `?prime<Enter>` |
| Repeat a search or reverse it | `n` / `N` |
| Jump to the matching delimiter while on a brace or parenthesis | `%` |
| Go to the first nonblank character or the end of a line | `^` / `$` |
| Go down six lines using relative line numbers | `6j` |
| Center the current line on screen | `zz` |

In plain Vim, character searches stay on one line. My LazyVim setup uses Flash, which can jump across visible lines. My local `Ctrl+c` clears both Flash and search highlights. For a visible destination several lines away, try LazyVim's `s`, type enough characters to identify the target, then press its label.

**Exercise.** Start on the first `c`. Delete the output prefix but keep the opening quote. Undo, then change only the message to `Done`.

```cpp
cout << "Loading" << endl;
```

<details>
<summary>Answer and the difference between f and t</summary>

`dt"` leaves `"Loading" << endl;`. Using `df"` would also remove the opening quote. Press `u`, then `f"` to reach the quote and `ci"Done<Esc>` to replace the contents.

```cpp
cout << "Done" << endl;
```

</details>

**Move on when** you can explain why `;` repeats a different action from `n`.

## Week 3. Repeat an edit

The dot command `.` repeats the last change. A movement between edits lets you aim that change somewhere else.

**Exercise.** Change the first and third messages to `ready`. Keep the middle one untouched.

```cpp
log("waiting");
log("keep me");
log("waiting");
```

<details>
<summary>Answer using search and dot</summary>

Start on the first `l`. Type `/waiting<Enter>`, then `ci"ready<Esc>`. Press `n` to reach the next match and `.` to repeat the edit. You can inspect each match before deciding whether to press dot.

For a whole-file replacement of the word with confirmation, use `:%s/\<waiting\>/ready/gc`. Here `%` selects the whole file, `g` includes multiple matches per line and `c` asks before each change. Use `y` to accept, `n` to skip and `q` to stop.

</details>

**Exercise.** Wrap each variable in a call to `log` and add a semicolon.

```cpp
salaire
prime
total
```

<details>
<summary>Answer using a macro</summary>

Start on the first line. Press `qa` to record into register a, then type `Ilog(<Esc>A);<Esc>j` and press `q` to finish. Run `2@a` to process the remaining two lines. The final `j` may stop at the end of the buffer after the last edit.

```cpp
log(salaire);
log(prime);
log(total);
```

`I` starts at the first nonblank character and `A` appends at the end, so the same steps work for different lengths. Inspect the recording with `:reg a`. Replay once with `@a` and repeat with `@@` when you want to check each line. Recording replaces that register's previous contents.

</details>

**Move on when** you can choose between dot for one change, a macro for several steps and substitution for a text pattern.

## Week 4. Work across files

Try this in a C++ project with a function called from several places. The language-aware shortcuts require an attached language server such as clangd.

1. Use `Space f f` to find a source file and `/calculerSalaire<Enter>` to find a call. Substitute a function name from your project.
2. With the cursor on the name, use `gd` to jump to its definition. Press `Ctrl+o` to go back and `Ctrl+i` to go forward through the jump list.
3. Use `gr` to inspect references. Compare those results with `Space /` searching for the same text. Text search can find comments and unrelated names too.
4. On a practice copy, try `Space c r` to rename the symbol. Review the affected files before saving. A language server can distinguish symbols with the same spelling in different scopes.
5. Use `Space b b` to switch back to the alternate buffer. If you keep two splits open, use `Ctrl+h` and `Ctrl+l` to move left and right. [LazyVim and Zellij notes](lazyvim.md#work-in-two-windows)

**Move on when** you can follow a function call into another file and return without using the explorer.

## A ten-minute routine

- Two minutes. Repeat yesterday's edit without looking at the answer.
- Five minutes. Try one exercise on a copy of your own code. Change the starting point or variable lengths.
- Three minutes. Write down one awkward edit, the keys you used and a shorter version to try next time.

When watching someone code, replay one edit at half speed. Identify the starting cursor position, the intended change and where the cursor lands. Try that edit on a different snippet. If it still works, you've learned something reusable.

## Reading list

| Resource | Where to start |
| --- | --- |
| [Vim manual, Small changes](https://vimhelp.org/usr_04.txt.html) | Read sections 4.1, 4.3 and 4.8 in your browser for operators, dot and text objects. |
| [Vim manual, Big changes](https://vimhelp.org/usr_10.txt.html) | Sections 10.1 and 10.2 cover macros and substitution. Try 10.5 for block edits. |
| [LazyVim keymaps](https://www.lazyvim.org/keymaps) | Look up a specific task when your keys differ from a video. Check [my local mappings](lazyvim.md) first. |
| [Practical Vim, Second Edition](https://pragprog.com/titles/dnvim2/) by Drew Neil | Optional paid book. Start with the chapter on the dot command and try one tip per session. |
| [Mastering the Vim Language](https://www.youtube.com/watch?v=wlR5gYd6um0) by Chris Toomey | Optional talk on combining operators and motions. Pause to predict each edit. |
