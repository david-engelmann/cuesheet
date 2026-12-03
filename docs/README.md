# How cuesheet works

Cuesheet answers one question for an agent harness. Given what the harness family can ever offer and what is true at one decision point, which actions are open right now, and why. It reads two recorded text files, evaluates the rules in the first against the facts in the second, and prints the result. It never runs an action, and it reads nothing beyond the two files it is handed.

[CONTRACT.md](../CONTRACT.md) is the specification. This page is a reader's guide to it, and where the two differ the contract wins.

## The two inputs

### The catalogue

A catalogue fixes every action one harness family can offer and declares every fact a context for that family can carry. It opens with a header naming the family, then declares facts, then lists actions.

```
catalogue <harness>
fact <name> values <value>, <value>, ...
fact <name> set-of <token>, <token>, ...
action <name>
requires <fact> is <value>
requires <fact> is-not <value>
requires <fact> has <token>
requires <fact> lacks <token>
fires <text>
fires-in-turn <text>
```

A value fact carries exactly one of its declared values at a time, and a set fact carries any subset of its declared tokens. The tests `is` and `is-not` read value facts, and `has` and `lacks` read set facts. An action's rule is the conjunction of its `requires` lines, so every test must pass for the action to be open, and an action must carry at least one test. The `fires` line says when the action is the right move, and the `fires-in-turn` line says what it produces for the next decision.

The committed [stagehand catalogue](../examples/stagehand.catalogue) declares four facts and seven actions.

### The context

A context records one harness at one decision point. It names the harness and the decision point, then records facts.

```
context <harness> <decision-point>
fact <name> = <value>
fact <name> = <token>, <token>, ...
```

A context may record any subset of the facts the catalogue declares. A fact it leaves out is missing, and every test on a missing fact fails, whichever of the four tests it is. The context must name the same harness family as the catalogue, and a mismatch is refused.

## The sheet and the gaps view

Both views come from one evaluation of the rules.

- The sheet lists every action whose tests all pass, as one cue per action, sorted by action name. A cue carries the action's fires and fires-in-turn text and one evidence line per test, in catalogue order, naming the fact, the test, the tested value, and the recorded value it was checked against.
- The gaps view lists every action the sheet leaves off, as one gap per action, sorted by action name. Each blocked line names a test that failed and what it was checked against, or `not recorded` when the context leaves the fact out.

A recorded set prints sorted. A sheet with no open action prints its header line alone and still exits 0.

With the committed [restricted context](../examples/restricted.context), only reading and searching are recorded and the usage window is outside.

```console
$ ./target/debug/cuesheet gaps examples/stagehand.catalogue examples/restricted.context
gaps stagehand quiet-hours
gap ask-human
blocked human-present is yes, not recorded
gap edit-file
blocked tools has edit, recorded read, search
blocked last-action is read-file, recorded none
gap run-command
blocked tools has run, recorded read, search
blocked usage-window is inside, recorded outside
gap send-update
blocked tools has message, recorded read, search
gap spawn-helper
blocked tools has spawn, recorded read, search
blocked usage-window is inside, recorded outside
```

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/cuesheet-quiet-hours-gaps-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="media/cuesheet-quiet-hours-gaps-light.svg">
    <img alt="cuesheet gaps view of the quiet-hours decision point" src="media/cuesheet-quiet-hours-gaps-light.svg" width="880">
</picture>

The quiet-hours sheet from the first-run command in the README is also captured here.

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/cuesheet-quiet-hours-sheet-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="media/cuesheet-quiet-hours-sheet-light.svg">
    <img alt="cuesheet sheet of the quiet-hours decision point" src="media/cuesheet-quiet-hours-sheet-light.svg" width="880">
</picture>

## The three commands

| Command | Reads | Prints |
|---|---|---|
| `cuesheet sheet <catalogue> <context>` | a catalogue and a context | the sheet |
| `cuesheet gaps <catalogue> <context>` | a catalogue and a context | the gaps view |
| `cuesheet catalogue <catalogue>` | a catalogue | the catalogue document, the catalogue in the recorded form the parser holds |

The catalogue document prints one line per declared fact and one block per action in declaration order, with each `requires` test printed as an evidence line. It shows exactly how the parser read the file.

## Exit codes

| Status | Meaning |
|---|---|
| 0 | The document printed, including a sheet or gaps view with nothing in it |
| 2 | A refusal, printed as one line starting `error:` on standard error. A file that cannot be read, a malformed catalogue or context, a harness mismatch, or a malformed invocation |
| 120 or 1 | The output stream could not take the document or the error line |

A refusal prints nothing on standard output, so a sheet is never partial.

```console
$ ./target/debug/cuesheet sheet examples/stagehand.catalogue examples/nope.context
error: the context file examples/nope.context cannot be read
```

## Where it lives in the source

| Part | File |
|---|---|
| Catalogue format and its refusals | [src/catalogue.rs](../src/catalogue.rs) |
| Context format and its refusals | [src/context.rs](../src/context.rs) |
| The line discipline both formats share | [src/lines.rs](../src/lines.rs) |
| Rule evaluation, the sheet and the gaps view | [src/sheet.rs](../src/sheet.rs) |
| Refusal messages | [src/errors.rs](../src/errors.rs) |
| Command line, printing and exit codes | [src/main.rs](../src/main.rs) |
