---
title: minishell
summary: A small Bash-like shell in C, with pipes, redirections, quotes, variables, signals and its own line editor with history.
stack: [C, Unix, Processes, termcap]
date: 2021-05-17
repo: https://github.com/ltouret/minishell
---

## What it is

A shell written in C for 42 school. It runs commands through `PATH`, chains them with `|` and `;`, handles `<`, `>` and `>>` redirections, quotes, escapes and `$VAR` expansion, and has the usual builtins: `echo`, `cd`, `pwd`, `export`, `unset`, `env` and `exit`.

## From a line to processes

Each line goes through a fixed pipeline: split on `;`, split each command on `|`, pull out the redirections and open their files, then expand variables and strip quotes to build `argv`. Quotes are tracked at every step, so a `|` or `;` inside quotes stays text.

Then the shell forks one child per command, wires them together with pipes and waits for all of them. `$?` gets the last exit status, including `130` and `131` when a child is stopped by `Ctrl-C` or `Ctrl-\`. Each child closes the pipe ends that aren't its own, because a reader only sees end of file once every write end is closed.

## Builtins that must not fork

A builtin like `cd` or `export` has to change the shell itself. Run in a forked child, it would change the child and be lost when the child exits. So when a builtin is the only command on the line, it runs in the shell's own process. Inside a pipeline it runs in a child like any other command.

## Its own line editor

There's no readline. The terminal is switched to non-canonical mode with echo off, so the shell reads one key at a time and draws the line itself: printable characters, backspace, `Ctrl-D` on an empty line to exit, and line wrapping. The arrow keys arrive as escape sequences, which I decode by hand to move through the history. The history starts from `~/.bash_history`, opened read-only so Bash's own file is never touched, and repeated lines in a row are stored once.
