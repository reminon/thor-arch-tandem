# CLAUDE.md

Read docs/STATE.md first. It is the source of truth for this project. Update it
at the end of every milestone and before ending a session, then commit.

## What this repo is
Tandem: a dual-screen launcher for the AYN Thor (SM8550) on Linux, plus an os/
builder. Goal: make os/ build a bootable "Tandem OS" image with Thorch (Arch
Linux ARM for the Thor) underneath instead of ArmadaOS, and port Tandem to it.

## Working rules
- The user works over SSH; show commands as code blocks, full updated command
  when something changes, never "same as last time".
- Never filter or truncate output shown to the user (no head/tail/grep trimming
  of results). Tee long output to a log file and tell the user where it is.
- Do things properly and generically (adapter layers, config), not hardcoded
  stopgaps.
- Give files as `cat > file <<'EOF'` heredocs when the user must create them.
- Do not put names, usernames or IP addresses into prompts or handoff text
  written for other tools or AIs.
- Mark anything untested as UNVERIFIED. Do not claim it works until it has run
  on a Thor.
- Scripts that write to disks default to dry-run and need an explicit --apply
  plus a typed confirmation.
- Never give ABL/bootloader write or flash commands without explicit
  confirmation from the user.
