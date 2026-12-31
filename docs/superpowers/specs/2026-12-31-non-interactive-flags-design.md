# Flags for running the scripts without questions

## Intent

Upload the folder to the NAC, run one command over SSH with every answer given as a flag, read the output and the exit code, done. Anything a script can ask, a flag can answer.

```
COPYFILE_DISABLE=1 tar cf - --exclude .git . | ssh root@NAC 'mkdir -p /var/temp/NAC_UNCHAINED && tar xf - -C /var/temp/NAC_UNCHAINED'

ssh -n root@NAC 'cd /var/temp/NAC_UNCHAINED && sh install-all.sh 01 06 --firmware=44.07.33.32 --base=CIROCCO-3008FL --no-reboot 2>&1' > install.log
echo $?
```

## Goals

- Every question of `install-all.sh` and `uninstall-all.sh` has a flag.
- The exit code is 0 only when what was asked for was done.
- Nothing is removed: without flags the dialogs, answers piped to the input, and the `NACU_*` variables work as before. One exit code changes (see "No answer").

## Non-goals

- Background runs, log files on the NAC, an upload tool.
- Changes to what a feature installs, or to `pack.bin`.

## Approaches

1. **Flags on the existing scripts - chosen.** Easy to find, one place for the logic. Upstream changes these files too, so a later pull may conflict.
2. Environment variables only. Smallest change, but hard to discover, and a typo is silently ignored.
3. A separate wrapper. Fewer upstream conflicts, but it has to repeat the logic of `install-all.sh`.

## Flags

| Flag | Where | Meaning |
|---|---|---|
| `--firmware=VERSION` | `install-all.sh`, every `install.sh` | the yes for this firmware. The NAC's files must say the same version, else nothing is installed and the version found is named. Only known versions are taken |
| `--base=NAME` | `install-all.sh` (06's `install.sh` has it) | the base for 06: a name from `bases/`, any case, or a number from 06's `about.txt`. An error when 06 is not among the chosen features |
| `--no-reboot` | both `-all` scripts (the single ones that reboot have it) | do not reboot, do not ask |
| `--reboot` | both `-all` scripts | reboot at the end without asking, only when something was done and nothing failed |

Flags and feature numbers go in any order. With flags but no numbers the dialog still asks for the features; the flags answer their own questions.

## Behaviour

- **Checked first:** in the `-all` scripts an unknown flag, an unknown base, or `--reboot` with `--no-reboot` stops the run with an error before anything is changed.
- **No answer:** when the input ends at the firmware question, `install-all.sh` exits 1 and names `--firmware=`. Today it exits 0. An answered "n" still exits 0.
- **No base given and no input:** 06 keeps its settings (first installation: the common ones), as just Enter does now; the output says so.
- **No reboot flag and no input:** no reboot, as now.
- **Output:** as now, errors on stderr and `!!` warnings on stdout; `2>&1` puts both in one log. A feature installed with a warning still counts as installed.
- **`ssh -n`** gives the scripts no input, so a forgotten flag cannot leave the command waiting.

## Building it

- `_framework/fw-detect.sh` is sourced by every installer and sees its arguments, so `--firmware=` is read there once for all ten.
- `install-all.sh` passes the base to 06 in `NACU_FEATURE_ANSWER`, as it does with a typed answer.
- Single scripts otherwise stay as they are: they go on ignoring unknown flags and get no `--reboot`. `install-all.sh 06 --reboot` does that for one feature.
- The code must run in BusyBox 1.21.1 ash.
- A test script runs both `-all` scripts on a PC in a temporary folder with stand-in features (`NACU_ROOT`), covering each flag, each error, and the old dialogs. It cannot replace a run on a real NAC.
- README: the flags and the upload example.
