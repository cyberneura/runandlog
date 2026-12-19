# What Run and Log can do

Run and Log runs the shell commands written in a Markdown file and writes each result back under its command, in
the same file. An AI agent writes the commands, you run them, and the agent reads the results from the file. This
page shows what you can do with it.

![Opening a Markdown file in the terminal, running the cells one by one, watching the output of a running test, and answering a password prompt](images/demo.gif)

- [The results go back into the same Markdown](#the-results-go-back-into-the-same-markdown)
- [Read the notes and run the cells one by one](#read-the-notes-and-run-the-cells-one-by-one)
- [See the output while the command runs](#see-the-output-while-the-command-runs)
- [Long output goes to its own file](#long-output-goes-to-its-own-file)
- [Answer password prompts without saving them](#answer-password-prompts-without-saving-them)
- [Run the cells in a window](#run-the-cells-in-a-window)
- [Stop a command and keep what it printed](#stop-a-command-and-keep-what-it-printed)
- [Run cells from a script or an agent](#run-cells-from-a-script-or-an-agent)

## The results go back into the same Markdown

![runandlog --list shows four cells, --run 1 runs the first, and the Markdown now has a result block under the command](images/cli-write-back.png)

Code blocks marked `shell`, `sh`, `bash` or `zsh` are cells. Running a cell writes a result block right under it,
with the cell number, the time, the exit status, how long it took and the output:

````markdown
```shell
git --version
```

<!-- runandlog:begin -->
Ran result: cell 1 - 2026-12-19 21:10:52 (exit 0, 0.10s, 1 lines)

```text
git version 2.54.0 (Apple Git-157)
```
<!-- runandlog:end -->
````

The file stays plain Markdown, so it can be read on GitHub or in any editor. Running a cell again replaces its old
result, so there is always exactly one result per cell. If the file was changed while the command ran, Run and Log
does not write over it.

## Read the notes and run the cells one by one

![The terminal view shows the title, a table and a sentence above each command, and the numbered cells with Run markers](images/tui-cells.png)

`runandlog file.md` opens the file in the terminal. Each cell shows its number, the heading above it, the sentences
and tables written for it, and the command with shell colors. Move with `j` / `k` and press Enter to run a cell, or
`a` to run them all in order. The marker of each cell shows what happened in this session: not run yet, running,
finished, or failed.

## See the output while the command runs

![While cell 2 runs, its newest lines of output are shown under the command](images/tui-running.png)

The output is shown while the command prints it, not when it ends. When the command finishes, the result in the
file is the same text.

## Long output goes to its own file

![Cell 3 printed 120 lines, so the result is a link to check-build-result-3.txt](images/tui-done.png)

Output of more than 50 lines (`--max-inline-lines`) is written to `<name>-result-<cell>.txt` next to the Markdown,
and the result block holds a link to it. To always use a file, write `out=` on the code block:

````markdown
```shell out=packages.txt
brew list
```
````

## Answer password prompts without saving them

![The status line asks "(demo@localhost) Password:" and shows the typed password as stars](images/tui-password.png)

Commands run without a terminal, so `sudo` or `ssh` cannot ask for a password in the normal way. Run and Log asks
for them: in the status line of the terminal view, in a dialog in the window, or on the terminal for `--run`. The
password goes only to the command. It is not in the output and is never written to the Markdown.

- `ssh` and `git` over HTTPS: nothing to add
- `sudo`: write `sudo -A`

## Run the cells in a window

`runandlog file.md --gui` opens the same document in a window (macOS; on Linux when built with the GUI). Each cell has
a Run button and a Copy button for its command, **Run all** runs every cell, and **Stop** ends the running command.
Tables in the notes are drawn as tables, and `Cmd+F` finds text in the commands and results. The password dialog has
a button that shows what you typed.

## Stop a command and keep what it printed

Ctrl-C (or **Stop** in the window) stops the running command and everything it started, and writes what it had
printed so far into the Markdown, marked as `cancelled`. `--timeout <seconds>` stops a cell that runs too long.

## Run cells from a script or an agent

Without the terminal view, `--list` prints the cells with their numbers, `--run 2` runs one cell (it can be given
more than once), and `--run-all` runs them all. The numbers are the same everywhere: in the list, in the window and
in each result block, so an agent can say "run cell 3" and then find the result of cell 3.
