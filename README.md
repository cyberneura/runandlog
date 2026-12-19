# Run and Log

A tool that runs the shell commands written in a Markdown file and writes the
results back into that same file.

Website: https://www.cyberneura.com/app/runandlog

It exists for a loop that comes up constantly: an AI agent asks a person to run a
command, the person runs it, and the agent reads the result. Run and Log keeps
that exchange inside a single file. Like an IPython notebook, command cells and
their results sit next to each other -- except the document stays plain Markdown.

![Opening a Markdown file in the terminal, running the cells one by one, watching the output of a running test, and answering a password prompt](docs/images/demo.gif)

## What it can do

**[See every feature with screenshots →](docs/features.md)**

- **Results in the same file.** Each `shell` block gets a result block under it with the exit status, the time and
  the output. Running it again replaces the old result.
- **Terminal view and window.** Read the notes and tables written for each command, and run cells one by one or all
  in order, in the terminal (`runandlog file.md`) or in a window (`--gui`, macOS).
- **Live output.** The output is shown while the command runs.
- **Long output in a file.** Over 50 lines goes to a separate file, linked from the Markdown.
- **Password prompts.** `sudo -A`, `ssh` and `git` over HTTPS can ask for a password; it goes to the command only
  and is never written to the file.
- **Stop and time limits.** Ctrl-C or Stop keeps what was printed so far; `--timeout` stops a cell that runs too long.
- **For scripts and agents.** `--list`, `--run N` and `--run-all` use the same cell numbers as the result blocks.

## Install

From a checkout:

```shell
cargo install --path crates/runandlog-cli                       # with the GUI
cargo install --path crates/runandlog-cli --no-default-features # without it
```

On macOS, through Homebrew:

```shell
brew install --cask cyberneura/tap/runandlog
```

From crates.io:

```shell
cargo install runandlog
```

Each installs the `runandlog` binary. Building the GUI needs the system webview,
which macOS has and Linux does not until `webkit2gtk-4.1` and `gtk3` are
installed -- `--no-default-features` drops it and leaves the CLI and TUI.

The releases page carries built binaries too: Apple Silicon with the GUI, signed
and notarized, and x86_64 Linux without it, so that one asks for no webview. It is
still a glibc build, so a distribution older than the one it was built on may
refuse it; build from source there.

## Usage

```shell
runandlog exam.md              # open the TUI
runandlog exam.md --list       # list the cells
runandlog exam.md --run 2      # run only cell 2 (may be repeated)
runandlog exam.md --run-all    # run every cell in order
runandlog exam.md --gui        # open the desktop app
```

A running command's output is shown as it is printed, not once the command has
finished: a non-interactive run prints it straight through, and the TUI and the
desktop app show the tail of it under the cell being run. What ends up in the
Markdown is the same text, so nothing appears twice.

During a non-interactive run (`--run` or `--run-all`), Ctrl-C stops the command
that is running -- along with the descendants still in its process group -- and
writes the output it produced up to that point back into the Markdown before
exiting with status 130.
Press it again to leave immediately without waiting for that write. SIGTERM does
the same and exits with 143, so a job runner can tell the two apart. In the TUI,
Ctrl-C stops the command the same way; see the key table below.

### Commands that ask for a password

Commands run without a terminal: stdin is empty, and they have no controlling
terminal either. A program that insists on one fails straight away rather than
waiting for input nobody can give it -- plain `sudo` reports that "a terminal is
required to read the password".

What such programs can use instead is an *askpass* helper, and runandlog provides
one. When a command asks through it, the question is put to you wherever you are
running runandlog: on the terminal (non-interactive runs), in the status line (TUI),
or in a dialog (desktop app). Your answer goes to the command and nowhere else --
it is not part of the output and is never written to the Markdown. In the desktop
app's dialog, the eye button next to the field shows what you have typed; every
new prompt starts hidden again.

| Program | How to write the cell |
|---|---|
| sudo | `sudo -A ...` (plain `sudo` also uses the helper on Linux when `DISPLAY` is set) |
| ssh | nothing to add (`SSH_ASKPASS` and `SSH_ASKPASS_REQUIRE=force` are set) |
| git over HTTPS | nothing to add (`GIT_ASKPASS` is set; a credential helper still comes first) |

An askpass you have set yourself (`SUDO_ASKPASS` and so on) is left in place.
A non-interactive run with no terminal to ask on -- from cron or CI -- offers no
helper, so the commands fail the way they would without one. Programs that read
other kinds of input from the terminal (a `y/N` confirmation, a full-screen
editor) cannot be answered; give them their input on the command line instead
(`apt-get -y`, `ssh -o BatchMode=yes`, ...).

### Options

| Option | Default | Description |
|---|---|---|
| `--max-inline-lines <N>` | 50 | Write output to a separate file once it exceeds this many lines |
| `--shell <PATH>` | `SHELL` environment variable | Shell the commands are handed to |
| `--cwd <DIR>` | Directory of the Markdown file | Working directory for the commands |
| `--timeout <SECONDS>` | unlimited | Time limit per cell. On expiry the whole process group is killed |
| `--gui` | - | Open in the desktop app (GUI) |
| `--license` | - | Print the license of Run and Log and of the libraries it is built from, and exit. Takes no file |

### TUI keys

| Key | Action |
|---|---|
| `j` / `k` (`↓` / `↑`) | Move the selection between cells |
| `Enter` / `r` | Run the selected cell |
| `a` | Run every cell in order (stops if a result cannot be written back) |
| `g` / `G` | Jump to the first / last cell |
| `PageUp` / `PageDown` | Scroll (any other key brings the selected cell back into view) |
| `R` | Reload the file |
| `q` / `Esc` | Quit (while a command is running, quitting waits for it to finish) |
| `Ctrl-C` | Quit at once, stopping the running command and keeping the output it produced |

When a command asks for a password, the prompt takes over the status line: type
the password (shown as `*`) and press `Enter` to send it or `Esc` to decline.
While the prompt is up, every key but `Ctrl-C` is typed into it.

While a cell runs, its last three lines of output are shown underneath it, in
place of the result of the previous run, and are replaced by the new result once
the command finishes. The marker beside each cell carries how far this session has
got: green for a cell that has not been run since the file was opened, yellow for
the one running now, blue for one that finished, red for one that failed, timed
out or was stopped. Commands are syntax-highlighted as shell -- the program run,
options, strings, variables, comments and operators each in their own colour --
and a finished cell's command is dimmed to one colour instead. Reloading the file clears
all of that -- after a reload, the cell at a given position need not be the one
that ran.

### The desktop app

`--gui` opens a window showing the same document the TUI shows: the file path,
then every cell with its command, a `▶ Run` button -- `↻ Re-run` once the cell
holds a result, since pressing it replaces that result -- and the result of the last
run. **Run all** runs every cell in order, **Stop** ends the command that is
running and keeps what it printed, **Reload** picks up edits made in an external
editor.

Each cell also has a `❐ Copy` button at the end of its header, which puts that
cell's command on the clipboard and shows a check for three seconds. It stays
available while a command is running, since copying changes nothing.

Commands are syntax-highlighted as shell, with the same colouring rules as the
TUI, in colours that follow the system's light or dark appearance.

A cell's header shows where it stands: a cell not yet run keeps the plain header,
the one running now has a light blue header, and a cell that already holds a
result has a grey one with its command faded, so that the cells still to come
stand out during a run-all.

`Cmd+F` (`Ctrl+F` on Linux and Windows) opens a find bar. It searches the
commands and results on screen as you type, case-insensitively, highlights every
match and shows which one you are on (`3 / 12`). `Enter` / `Shift+Enter` (or the
arrow buttons, or `Cmd+G` / `Shift+Cmd+G`) step to the next and previous match and
scroll it into view, and `Esc` closes the bar and clears the highlights. The search
follows the output of a running command as it arrives. Highlighting needs a webview
with the CSS Custom Highlight API (macOS 14.2 / Safari 17.2 or later); an older one
still finds, counts and scrolls to each match without colouring it.

The cell being run shows what the command is printing, scrolled to the newest
line, and the finished result takes its place when the command ends. Only the tail
is kept: a command that prints without stopping fills neither the window nor its
memory, and the whole output goes into the Markdown either way.

Results are written back to the Markdown exactly as they are from the CLI and the
TUI: the same markers, the same separate-file handling, the same refusal to write
when the file changed while a command was running. Parsing, running and writing
all go through `runandlog-core` and the same `session` module, so the two front
ends cannot drift apart.

The GUI is a [Tauri](https://tauri.app/) app and needs the system webview
(`webkit2gtk-4.1` and `gtk3` on Linux) at build time. It is on by default; to
build the CLI and TUI alone, drop it:

```shell
cargo build --no-default-features
```

Such a build still accepts `--gui`, but reports that this build has no GUI rather
than opening a window.

**Third-Party Licenses**, right below **About** in the app menu (in the Help menu
on Linux), opens a window with the license of Run and Log and of the libraries it
is built from -- the same text `runandlog --license` prints.

## Writing the Markdown

### Blocks that get run

A fenced code block becomes a cell when its info string is `shell`, `sh`, `bash`,
or `zsh`. Blocks in any other language are left alone.

**Cells are numbered from 1, in the order they appear in the file.** That is the
number `--list` prints, `--run N` takes, the TUI and the desktop app show, and
the result block names. Headings are not it: they are written by hand and need
not be numbered, need not be one per cell, and fall out of step as soon as a cell
is inserted. Anything reading the file -- a person or an agent -- should work
from the number in the result block.

Inserting or deleting a block moves every number after it. Running anything in
the file brings the result blocks already in it back in step, so the numbers are
right again from the next run onwards; only the first line of a result block is
rewritten.

````markdown
```shell
date
```
````

Several lines in one block are run together in a single shell invocation.

````markdown
```shell
ls /opt
ls /tmp
```
````

### The text around the cells

The TUI and the desktop app show the rest of the document alongside the cells,
so that a cell can be read with the explanation written for it:

- The last heading above a cell (since the previous cell) is shown in the cell's
  head, next to its number. `--list` prints it after the command, as `# heading`.
- Paragraphs between that heading and the cell are shown in the cell, above the
  command.
- Anything before that heading -- the document's title and introduction, say --
  is shown above the cell, and the text after the last cell below it.

Only headings, paragraphs and pipe tables are shown. Paragraphs are shown as
written (inline Markdown is not rendered); the GUI draws pipe tables
(`| a | b |` over `|---|---|`) as tables, while the TUI shows their lines as
written. Other code blocks, HTML comments, result blocks and front matter are
left out. This is for display only; it plays no part in running or writing back.

### Results

Running a cell writes a result block directly after it.

````markdown
```shell
date
```

<!-- runandlog:begin -->
Ran result: cell 1 - 2026-08-14 09:53:32 (exit 0, 0.02s, 1 lines)

```text
Fri Aug 14 09:53:32 JST 2026
```
<!-- runandlog:end -->
````

The first line carries the cell number, when the run started, how it ended, how
long it took, and how many lines it printed.

The result is wrapped in HTML comment markers. They are valid Markdown, they do
not show up when rendered, and they let a re-run replace the previous result
reliably -- so no matter how many times a cell runs, exactly one result block
remains. Nothing reads the first line to find the block, so a result written
before the number existed is replaced the same way.

### Sending the result to a separate file

Output longer than `--max-inline-lines` (50 by default) is written to
`<markdown name>-result-<cell number>.txt`, and only a link to it goes into the
Markdown.

To always use a separate file regardless of length, designate the destination up
front. There are two ways to do it.

Put a `Result:` paragraph right after the block, with the destination as a link:

````markdown
```shell
date
```

Result:
[date-command-result.txt](date-command-result.txt)
````

Or write `out=` in the fence info string:

````markdown
```shell out=date-command-result.txt
date
```
````

The destination must stay under the directory holding the Markdown file. An
absolute path, one containing `..`, and one naming a directory that already
exists are all ignored, and the output goes where it normally would (inline, or
into an auto-numbered file).

A destination containing spaces is written as `[a b.txt](<a b.txt>)`, since a
bare Markdown link target cannot contain them.

## Layout

| Crate | Role |
|---|---|
| `crates/runandlog-core` | Markdown parsing, command execution, result formatting, shell syntax highlighting. A pure core with no file IO |
| `crates/runandlog-cli` | The `runandlog` binary: CLI, TUI, GUI, and file IO |

All three front ends sit on the same `runandlog-core` and the same `session`
module, so that the parsing rules and the write-back rules cannot drift apart.

## Development

```shell
cargo test          # all tests
cargo clippy --all-targets
cargo fmt --all
```

`examples/exam.md` is a sample for trying things out. **Running a document
rewrites it** and leaves result files beside it, so the sample is never run where
it sits. This script copies it into a directory git ignores and runs the copy, so no
number of trials shows up in `git status`.

```shell
examples/run-example.sh              # open the TUI
examples/run-example.sh --run-all    # run every cell
examples/run-example.sh --gui        # open the desktop app
```

Arguments are passed straight through. The binary is built from the current tree,
or set `RUNANDLOG` to try one that already exists.

## License

Run and Log is released under the [MIT License](LICENSE).

## Third-party licenses

The released binaries are built from open source libraries whose licenses ask for
their notices to travel with the binary. They are listed, with the license texts,
in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt), which is also compiled into
`runandlog` itself:

- `runandlog --license` prints it, after Run and Log's own license
- in the desktop app, **Third-Party Licenses** in the app menu shows the same text

The file covers both release builds (macOS with the desktop app, Linux with the CLI
and TUI only) and is generated, not written by hand. After adding or upgrading a
dependency, generate it again and commit the result:

```shell
cargo install cargo-about --locked --features cli   # once
scripts/generate-third-party-notices.sh
```

`cargo test` fails while the file is out of step with `Cargo.lock`.
