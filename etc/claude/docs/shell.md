# Shell scripting

Read before writing or editing shell scripts. See `environment.md` for the
machine layout (XDG paths, OS targets) these scripts run on.

## Portability

Target POSIX `sh`. The same scripts run on macOS, Debian/Raspbian, and Alpine.
Avoid GNU-only flags and bashisms unless the script explicitly uses a `bash`
shebang. Prefer portable constructs over GNU coreutils extensions. Also keep
in mind that Alpine uses musl instead of glibc.

## `~/bin` helpers

There's nicities for scripting available in `~/bin`. Prefer them over
reinventing the same logic. Most important are:

- `err <message>` prints `<script>: message` to stderr and exit 1.
  In `-e` mode this aborts the script.
  Example: `err "unsupported option"`.

- `warn <message>` prints `<script>: message` to stderr and exit 0.
  In `-e` mode this does not abort the script.
  Example: `warn "failed to resolve, skipping"`.

- `has <command>` returns 0 if `<command>` is in PATH.
  Use instead of the clunky `command -v <command> >/dev/null`.
  Example: `if has pandoc; then ...; fi`.

- `required <command>` declares a dependency at the top of a script.
  In `-e` mode this aborts the script via `err`.
  Example: `required pandoc`.

- `prompt` for y/n confirmation, exit status reflects the answer.
  `-y` makes Yes the default, `-n` makes No the default.
  Example: `if prompt -y "Are you sure?"; then`

- `quiet <command>` runs a command with all output suppressed (both stdout and stderr).
  Always prefer this over redirecting command output.
  Example: `quiet grep -r foo .`.

- `swallow <command>` runs a command with stderr suppressed.
  This is the same as `quiet -e`. Prefer using this over `quiet`.
  Example: `swallow grep -r foo .`.

- `try <command>` runs a command, suppresses all output, and always exits 0.
  Useful when you want to attempt something and don't care if it fails.
  Example: `try rm /tmp/lockfile`.

- `mkpriv [prefix]` creates a private temporary directory, preferably in memory.
  Use this instead of `mktemp` when working with sensitive data.
  Example `mkpriv smth`.

Other noteworthy scripts are `lower`, `upper`, `trim`, `sluggify`, `uri`, `digest`,
for basic text transformation. All take input from $1 and fall back to stdin.

## Shell libraries

The following libraries are made available from `~/bin`:

- `arg`: argument parsing for bash and sh.
- `memo`: memoization of command output.
- `dotenv`: working with .env files.

## Process control

The following programs are made available from `~/bin`:

- `spawn`: starts long-running jobs in the background and terminates them correctly.
- `log`: runs a command in the background, prefixing each output line with its name and a timestamp.
- `recipe`: Make-style targets that use the file-system to rebuild files.

These are mainly meant for dev workflows, not for scripting.

## Completions

Programs in `~/bin` provide completions with two subcommands:

- `<prog> complete <prog> [words...] <current>` receives the command line up
  to the cursor, parses it, and prints candidates one per line, filtered on the
  prefix `<current>`. Candidates ending in `/` get no trailing space.
- `<prog> completions <shell>` prints thin glue (bash, zsh) that only forwards
  the command line to `complete`. It uses `command <prog>` to bypass shell
  functions with the same name.

The grammar lives only in `complete`, never put it in `completions`.

Shell rc files load completions with `eval "$(memo <prog> completions <shell>)"`.

See `wt`, `rc` (POSIX sh) and `sec`, `passport` (bash) for examples.

## Style

- POSIX `sh` (`#!/bin/sh`) unless bash features are genuinely needed.
- Omit quotes if it doesn't break the program, but be consistent. If quoting
  is needed in one place in a script, apply it everywhere.
- Single quotes for short state/enum-like strings, double quotes for textual
  messages and anything with interpolation.
