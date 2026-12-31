# Non-interactive Flags Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every question the install and uninstall scripts ask can be answered by a flag, with an exit code that can be trusted over SSH.

**Architecture:** `_framework/fw-detect.sh`, which every installer sources, reads `--firmware=` from the caller's arguments and turns it into the existing `NACU_FW_OK`. `install-all.sh` and `uninstall-all.sh` get a strict argument parser that runs before anything else; the base goes to 06 through the existing `NACU_FEATURE_ANSWER`.

**Tech Stack:** POSIX sh (BusyBox 1.21.1 ash on the NAC, dash on the PC for tests). No dependencies.

**Spec:** `docs/superpowers/specs/2026-12-31-non-interactive-flags-design.md`

## Global Constraints

- Code runs in BusyBox 1.21.1 ash: no arrays, no `[[`, no `local`, no `command`.
- Without flags, the dialogs, answers piped to the input and the `NACU_*` variables work as before. The one changed exit code: input that ends at the firmware question gives 1, not 0. An answered "n" or just Enter still gives 0.
- Errors go to stderr as `[NAC UNCHAINED] ERROR: ...`, exit 1, before anything is changed.
- `pack.bin` files, single `install.sh` / `uninstall.sh` files and 06 are not edited.
- LF line endings. Comments in the plain style of the files; variables in `fw-detect.sh` start with `fw_` or `FW_`.
- `BASE` is already taken in both `-all` scripts (`/opt/nac-unchained`): the flag's value is `PICK_BASE`.
- Commits end with `Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>`. Nothing is pushed.

## Review Focus

- Flags but no feature numbers (an empty `$LIST`) and no input: exit 1, not "nothing chosen" with 0 (Tasks 1 and 3).
- `NACU_FW_OK` left in the environment with another version: the flag wins (Task 1).
- Base written as people write it (`cirocco-3008fl`, `base-cirocco-3008fl`, `2`) and the feature as `6`: accepted (Task 2).
- The NAC refuses the reboot asked for with `--reboot`: exit 1 (Tasks 2 and 3).
- 06 picked in the dialog but left out because 04 is installed, with `--base=` given: an error, nothing installed (Task 2).

## Files

- Create `tests/flags.sh`: runs the `-all` scripts in a temporary folder with stand-in features.
- Modify `_framework/fw-detect.sh`: `--firmware=`, and "no answer" told apart from "no".
- Modify `install-all.sh`, `uninstall-all.sh`: parser, base, reboot.
- Modify `README.md`: flags and the SSH example.

---

### Task 1: `--firmware=` and strict arguments

**Files:**
- Create: `tests/flags.sh`
- Modify: `_framework/fw-detect.sh` (header, `fw_confirm`, end of file), `install-all.sh` (header, after the helper functions, both branches of `if [ $# -eq 0 ]`)

**Interfaces:**
- Produces in `fw-detect.sh`: `FW_FLAG` (the version from `--firmware=`, empty when not given); `fw_confirm` returns `3` when the input ended without an answer.
- Produces in `install-all.sh`: `die MESSAGE...`; `FLAGS` (1 when any flag was given); `ENDED` (1 once `ask` met the end of the input); `REBOOT` (empty, `yes` or `no`); `PICK_BASE` and `PICKED_BASE` (0/1). After parsing, `$@` holds only the feature numbers.
- Produces in `tests/flags.sh`: `fresh`, `run`, `check`, `ran`, as below.

- [ ] **Step 1: Write the harness and the failing tests in `tests/flags.sh`**

```sh
#!/bin/sh
# Tests of the flags of install-all.sh and uninstall-all.sh, on a PC: sh tests/flags.sh
# Stand-in features in a temporary folder; md5sum, id, sync and reboot are stand-ins too.
REPO=$(cd "$(dirname "$0")/.." && pwd)
SH=${TEST_SH:-dash}
W=$(mktemp -d) || exit 1
trap 'rm -rf "$W"' EXIT
BAD=0
FW=44.07.33.32

fresh() {      # a new package folder $W/pkg and a new NAC $W/nac with firmware $FW
    rm -rf "$W/pkg" "$W/nac" "$W/bin"; mkdir -p "$W/pkg" "$W/nac" "$W/bin"
    cp -R "$REPO/_framework" "$REPO/install-all.sh" "$REPO/uninstall-all.sh" "$W/pkg/"
    printf '#!/bin/sh\ncat "$1"\n' > "$W/bin/md5sum"           # a marker file holds its own MD5
    printf '#!/bin/sh\nexit 0\n' > "$W/bin/sync"
    printf '#!/bin/sh\necho reboot >> "$NACU_ROOT/ran"\n[ ! -e "$NACU_ROOT/no-reboot" ]\n' > "$W/bin/reboot"
    chmod +x "$W/bin"/*
    sed -n "s/^$FW \([0-9a-f]*\) \(.*\)/\1 \2/p" "$REPO/_framework/fw-detect.sh" | while read -r m p; do
        mkdir -p "$W/nac$(dirname "$p")"; echo "$m" > "$W/nac$p"
    done
    for f in 01_One 04_Four 06_Six; do
        n=${f%%_*}; d=$W/pkg/$f; mkdir -p "$d"
        printf 'NAME=%s\nFIRMWARE=%s\n' "$f" "$FW" > "$d/about.txt"
        cat > "$d/install.sh" <<EOS
ROOT=\$(cd "\$(dirname "\$0")/.." && pwd)
. "\$ROOT/_framework/fw-detect.sh"
fw_confirm $n "\$ROOT" $n || exit 1
[ ! -e "\$NACU_ROOT/fail-$n" ] || exit 1
echo "in $n \${NACU_FEATURE_ANSWER:-}" >> "\$NACU_ROOT/ran"
mkdir -p "\$NACU_ROOT/opt/nac-unchained/features/$n-x"
EOS
        cat > "$d/uninstall.sh" <<EOS
[ ! -e "\$NACU_ROOT/fail-$n" ] || exit 1
echo "un $n" >> "\$NACU_ROOT/ran"
rm -rf "\$NACU_ROOT/opt/nac-unchained/features/$n-x"
EOS
    done
    cp "$REPO/06_AA_Proxy_Cluster_Map/about.txt" "$W/pkg/06_Six/about.txt"
    cp -R "$REPO/06_AA_Proxy_Cluster_Map/bases" "$W/pkg/06_Six/bases"
}
run() {        # INPUT SCRIPT ARGS... -> RC, $W/out, $W/err. INPUT is a printf format; "" = no input at all
    r_in=$1; r_s=$2; shift 2
    printf "$r_in" | PATH="$W/bin:$PATH" NACU_ROOT="$W/nac" NACU_ASK_FW=1 NACU_ASK_FEATURES=1 NACU_ASK_REBOOT=1 \
        "$SH" "$W/pkg/$r_s" "$@" > "$W/out" 2> "$W/err"
    RC=$?
}
ran() { tr '\n' ';' < "$W/nac/ran" 2>/dev/null; }      # what the stand-ins did, like "in 01 ;reboot;"
check() {      # NAME WANTED-RC WANTED-ran [TEXT that stdout or stderr must have]
    if [ "$RC" = "$2" ] && [ "$(ran)" = "$3" ] && { [ -z "${4:-}" ] || cat "$W/out" "$W/err" | grep -qF -e "$4"; }; then
        echo "ok    $1"
    else
        BAD=$((BAD + 1)); echo "FAIL  $1: rc=$RC ran=$(ran)"; sed 's/^/      /' "$W/out" "$W/err"
    fi
}

# --- the dialogs as they were
fresh; run '01\ny\nn\n' install-all.sh;             check "dialog" 0 "in 01 ;"
fresh; run 'y\ny\n' install-all.sh 01;              check "numbers, piped answers" 0 "in 01 ;reboot;"
fresh; run 'n\n' install-all.sh 01;                 check "answered no" 0 ""
fresh; run '\n' install-all.sh 01;                  check "just Enter is no" 0 ""
fresh; run '' install-all.sh;                       check "dialog without input, no flags" 0 ""
# --- firmware
fresh; run '' install-all.sh 01 --firmware=$FW;     check "firmware flag" 0 "in 01 ;"
fresh; run '' install-all.sh --firmware=$FW 1;      check "flag before the number" 0 "in 01 ;"
fresh; run '01\n' install-all.sh --firmware=$FW;    check "flag in the dialog" 0 "in 01 ;"
fresh; run '' install-all.sh 01;                    check "no answer" 1 "" "--firmware="
fresh; run '01\n' install-all.sh;                   check "no answer in the dialog" 1 "" "--firmware="
fresh; run '' install-all.sh 01 --firmware=44.02.16.52; check "another firmware" 1 "" "$FW"
fresh; run '01\n' install-all.sh --firmware=44.02.16.52; check "another firmware, dialog" 1 "" "$FW"
for v in 1.2.3 unknown ''; do
    fresh; run '' install-all.sh 01 --firmware=$v;  check "not a known version: '$v'" 1 "" "44.02.16.52"
done
fresh; export NACU_FW_OK=44.02.16.52; run '' install-all.sh 01 --firmware=$FW; unset NACU_FW_OK
check "the flag wins over NACU_FW_OK" 0 "in 01 ;"
fresh; run '' 01_One/install.sh --no-reboot --firmware=$FW; check "single installer" 0 "in 01 ;"
fresh; run '' 01_One/install.sh;                    check "single installer, no answer" 1 "" "--firmware="
# --- arguments
fresh; run 'y\n' install-all.sh 01 --bogus;         check "unknown flag" 1 "" "--bogus"
fresh; run '' install-all.sh --firmware=$FW;        check "flags, no numbers, no input" 1 ""

echo; [ "$BAD" = 0 ] && echo "all passed" || { echo "$BAD failed"; exit 1; }
```

- [ ] **Step 2: Run it to see it fail**

Run: `sh tests/flags.sh`
Expected: the first five (the old dialogs) are `ok`; the new ones `FAIL`; exit 1. If one of the first five fails, the harness is wrong: fix that first.

- [ ] **Step 3: `_framework/fw-detect.sh`**

- At the end of the file, at top level: `for fw_arg in "$@"` (a sourced file sees the caller's arguments) set `FW_FLAG` from `--firmware=*`. When the flag was given and its value is not in the version list of `fw_known` (this includes empty and `unknown`): the error on stderr with the known versions, `exit 1`. Else `NACU_FW_OK=$FW_FLAG`. No flag: `FW_FLAG=""`, and `NACU_FW_OK` is not touched.
- `fw_confirm`: when `read` ends with nothing read, say on stderr `[NAC UNCHAINED] ERROR: no answer - nothing installed. Without questions: --firmware=VERSION (this NAC: $FW_VERSION)` and return 3. All else stays.
- Header: describe the flag and return code 3; add a version note in the style of the present one.

- [ ] **Step 4: `install-all.sh`**

- `die()` next to `say()`. `ask` sets `ENDED=1` where it returns 1; `ENDED=0` at the start.
- After the line that sets `ALL`: parse `"$@"`. `--firmware=*` (checked already by `fw-detect.sh`), `--base=*` and `base=*` (`PICK_BASE`, `PICKED_BASE=1`), `--reboot`, `--no-reboot`; any other `-*` is `die "unknown flag: ..."` listing the flags; the rest are numbers. `--reboot` with `--no-reboot` is an error. Then `set -f; set -- $NUMS; set +f`.
- Dialog: where `choose` or `resolve` gives up, exit 1 instead of 0 when `FLAGS` and `ENDED` are both 1. With `FW_FLAG` set, call `fw_confirm "$SEL" "$HERE" $SEL || exit 1` in place of the question (it does not ask then). Without it ask as now; when `ENDED` is 1 after it, `die` with the text of Step 3.
- Numbers: the present `case $?` already gives 1 for return code 3.
- Header comment: the four flags. `--base` and the reboot flags do their work from Task 2 on.

- [ ] **Step 5: Run the tests**

Run: `sh tests/flags.sh && TEST_SH=sh sh tests/flags.sh`
Expected: `all passed` twice.

- [ ] **Step 6: Commit**

`git add tests _framework install-all.sh && git commit -m "install: --firmware= answers the firmware question, no answer is an error"`

---

### Task 2: `--base=`, `--reboot`, `--no-reboot` in `install-all.sh`

**Files:**
- Modify: `install-all.sh` (`questions`, before the first installer, the end)
- Test: `tests/flags.sh` (above the final `echo` line)

**Interfaces:**
- Consumes: `die`, `REBOOT`, `PICK_BASE`, `PICKED_BASE`, `has`, `folder_of`, `about`, `ANSWERS` (words `NN=answer`).
- Produces: `base_answer VALUE` prints the answer to hand to 06, returns 1 when there is no such base.

- [ ] **Step 1: Write the failing tests**

```sh
# --- base
for b in CIROCCO-3008FL cirocco-3008fl base-cirocco-3008fl; do
    fresh; run '' install-all.sh 6 --firmware=$FW --base=$b; check "base $b" 0 "in 06 cirocco-3008fl;"
done
fresh; run '' install-all.sh 06 --firmware=$FW --base=2;   check "base by number" 0 "in 06 2;"
fresh; cp "$W/pkg/06_Six/bases/base-cirocco-508.config" "$W/pkg/06_Six/bases/mine.config"
run '' install-all.sh 06 --firmware=$FW --base=mine;       check "a base of one's own" 0 "in 06 mine;"
for b in nope 99 ''; do
    fresh; run '' install-all.sh 01 06 --firmware=$FW --base=$b; check "no such base: '$b'" 1 "" "CIROCCO-3008FL"
done
fresh; run '' install-all.sh 01 --firmware=$FW --base=CIROCCO-508; check "base without 06" 1 "" "06"
fresh; mkdir -p "$W/nac/opt/nac-unchained/features/04-x"
run '01 06\n' install-all.sh --firmware=$FW --base=CIROCCO-508;    check "base, 06 left out" 1 "" "06"
fresh; run '' install-all.sh 06 --firmware=$FW;            check "no base, no input" 0 "in 06 ;" "no answer"
fresh; run 'y\n3\nn\n' install-all.sh 06;                  check "base typed as before" 0 "in 06 3;"
# --- reboot
fresh; run 'y\n' install-all.sh 01 --firmware=$FW --no-reboot; check "no reboot" 0 "in 01 ;"
fresh; run '' install-all.sh 01 --firmware=$FW --reboot;   check "reboot" 0 "in 01 ;reboot;"
fresh; touch "$W/nac/fail-06"
run '' install-all.sh 01 06 --firmware=$FW --reboot;       check "no reboot after a failure" 1 "in 01 ;" "not rebooting"
fresh; touch "$W/nac/no-reboot"
run '' install-all.sh 01 --firmware=$FW --reboot;          check "reboot refused" 1 "in 01 ;reboot;"
fresh; run '' install-all.sh 01 --firmware=$FW --reboot --no-reboot; check "both reboot flags" 1 ""
```

- [ ] **Step 2: Run it to see them fail**

Run: `sh tests/flags.sh`
Expected: Task 1's tests `ok`; `base ...`, `no such base ...` and `reboot` among the `FAIL`s.

- [ ] **Step 3: The base**

- `base_answer VALUE`: normalise as `plain` in `06_AA_Proxy_Cluster_Map/install.sh` does (only `[!-~]`, small letters), then drop `.config` and `base-`. Digits only: valid when a word of 06's `ASK_ANSWERS`, printed as it is. Else compare with every file of 06's `bases/*.config` normalised the same way, and print the normalised name.
- With `PICKED_BASE=1`, once the features are settled in either branch and before the firmware is confirmed: `die` when 06 is not among them; `die` when `base_answer` fails, listing the names from `bases/` in capitals.
- `ANSWERS` starts as `06=<answer>` instead of empty then, and `questions` skips a feature that has an answer in `ANSWERS`.
- In `questions`, when `ask` meets the end of the input: `say "$qs_n: no answer - ${qs_t:-no answer}"`, where `qs_t` is the `ASK_ENTER` text.

- [ ] **Step 4: The reboot**

At the end of the script, after the `NACU_ROOT` and "nothing was installed" lines, which stay: `no` exits `$rc`; `yes` with `rc` not 0 says `!! not rebooting: something failed` and exits `$rc`; `yes` with `rc` 0 reboots without asking; empty asks as now. Put the present reboot command in `do_reboot`, used by both ways. When it fails after `--reboot`, exit 1; after a typed y, `$rc` as now.

- [ ] **Step 5: Run the tests**

Run: `sh tests/flags.sh && TEST_SH=sh sh tests/flags.sh`
Expected: `all passed` twice.

- [ ] **Step 6: Commit**

`git add tests install-all.sh && git commit -m "install-all: --base=, --reboot and --no-reboot"`

---

### Task 3: `uninstall-all.sh` and the README

**Files:**
- Modify: `uninstall-all.sh`, `README.md` (Installation, Uninstallation)
- Test: `tests/flags.sh`

**Interfaces:**
- Consumes: nothing from `install-all.sh`; the two scripts share no code today and each keeps its own helpers. Same names: `die`, `FLAGS`, `ENDED`, `REBOOT`, `do_reboot`.

- [ ] **Step 1: Write the failing tests**

```sh
# --- uninstall-all.sh
have() { fresh; mkdir -p "$W/nac/opt/nac-unchained/features/01-x"; }
have; run '1\ny\nn\n' uninstall-all.sh;       check "remove: dialog" 0 "un 01;"
have; run 'y\n' uninstall-all.sh 01;          check "remove: reboot typed" 0 "un 01;reboot;"
have; run '' uninstall-all.sh 01;             check "remove: no input" 0 "un 01;"
have; run 'y\n' uninstall-all.sh --no-reboot 1; check "remove: no reboot" 0 "un 01;"
have; run '' uninstall-all.sh 01 --reboot;    check "remove: reboot" 0 "un 01;reboot;"
have; touch "$W/nac/fail-01"; run '' uninstall-all.sh 01 --reboot; check "remove: failed" 1 ""
have; touch "$W/nac/fail-04"; run '' uninstall-all.sh 01 04 --reboot
check "remove: no reboot after a failure" 1 "un 01;" "not rebooting"
have; touch "$W/nac/no-reboot"; run '' uninstall-all.sh 01 --reboot; check "remove: reboot refused" 1 "un 01;reboot;"
have; run '' uninstall-all.sh 01 --bogus;     check "remove: unknown flag" 1 "" "--bogus"
have; run '' uninstall-all.sh 01 --reboot --no-reboot; check "remove: both reboot flags" 1 ""
have; run '' uninstall-all.sh --no-reboot;    check "remove: flags, no numbers, no input" 1 ""
have; run '' uninstall-all.sh;                check "remove: dialog without input" 0 ""
```

- [ ] **Step 2: Run it to see them fail**

Run: `sh tests/flags.sh`
Expected: `remove: reboot`, `remove: unknown flag` and `remove: flags, no numbers, no input` among the `FAIL`s.

- [ ] **Step 3: `uninstall-all.sh`**

The parser of Task 1 with only `--reboot` and `--no-reboot`, the reboot of Task 2 Step 4, and exit 1 when flags were given and the input ends at `choose` or at `Remove these?`. Header comment: the flags.

- [ ] **Step 4: Run the tests**

Run: `sh tests/flags.sh && TEST_SH=sh sh tests/flags.sh`
Expected: `all passed` twice.

- [ ] **Step 5: README**

- Replace the "Without questions, by numbers" example (it does ask today) with a section "Without questions, over SSH": the upload and run commands of the spec, its flag table, why `ssh -n`, and that exit code 0 means everything asked for was done. Say that `--firmware=` works with a single installer too, and that without `--base=` 06 keeps its settings.
- Uninstallation: `ssh -n root@NAC 'cd /var/temp/NAC_UNCHAINED && sh uninstall-all.sh 03 --no-reboot 2>&1'`.

- [ ] **Step 6: Commit**

`git add tests uninstall-all.sh README.md && git commit -m "uninstall-all: --reboot and --no-reboot; README: running over SSH"`

---

## After the tasks: on a real NAC (the owner)

The PC tests use stand-in features. Before relying on the flags, on the NAC: a run with a wrong `--firmware=` (must change nothing), then one feature with `--no-reboot`, reading the log and the exit code.
