# Examples

Every file here is synthetic and written for this repo. The output files are what the commands print for the inputs beside them, and the test suite checks that they still match.

## Inputs

| File | What it is |
|---|---|
| [stagehand.catalogue](stagehand.catalogue) | The catalogue for a harness family called stagehand. Four facts (tools, human-present, usage-window, last-action) and seven actions |
| [ordinary.context](ordinary.context) | The after-read decision point. Five tools recorded, a person present, inside the usage window, the last action a file read |
| [restricted.context](restricted.context) | The quiet-hours decision point. Only read and search recorded, outside the usage window, the last action recorded as none, and human-present left out |

## Outputs

| File | Command that prints it |
|---|---|
| [ordinary.sheet](ordinary.sheet) | `./target/debug/cuesheet sheet examples/stagehand.catalogue examples/ordinary.context` |
| [ordinary.gaps](ordinary.gaps) | `./target/debug/cuesheet gaps examples/stagehand.catalogue examples/ordinary.context` |
| [restricted.sheet](restricted.sheet) | `./target/debug/cuesheet sheet examples/stagehand.catalogue examples/restricted.context` |
| [restricted.gaps](restricted.gaps) | `./target/debug/cuesheet gaps examples/stagehand.catalogue examples/restricted.context` |
| [stagehand.document](stagehand.document) | `./target/debug/cuesheet catalogue examples/stagehand.catalogue` |

Run them from the repository root after `cargo build`. To check one against its committed output, compare the two.

```sh
./target/debug/cuesheet sheet examples/stagehand.catalogue examples/restricted.context | diff - examples/restricted.sheet
```

The diff prints nothing when they match.
