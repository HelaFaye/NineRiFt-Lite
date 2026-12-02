# Agent Instructions

## Working method
- Read this file, the README, contribution/build instructions, and the relevant source before editing. Trace the actual call path and data flow; do not infer behavior from filenames or old notes alone.
- Check the current branch, worktree status, diff, remotes, and submodules before changing anything. Preserve existing user edits and uncommitted work; never reset, clean, force-push, or overwrite it to make a task easier.
- Make small, reviewable changes. Prefer short sequential shell commands whose failures remain visible; do not use `set -e`, `exec`, or `exit` to bundle multi-step work.
- Distinguish implemented behavior from plans, guesses, and unverified hardware behavior.

## Plans, progress, and handoffs
- For substantial or multi-step work, keep the repository's plan, progress log, and engineering handoff current. Read them before work, update them as decisions or evidence change, and update the relevant documents at the end of each work session.
- Record what changed, why, exact verification performed (commands and CI run links when available), results, remaining gaps, and the next actionable steps. Do not mark work complete merely because code was written.
- Reuse the existing documentation structure. Create a new plan/progress/handoff document only when the work warrants a durable record; avoid duplicate or stale status documents.

## Verification and claims
- Before claiming success, inspect the diff and run the narrowest relevant tests, then broader build/integration checks affected by the change. Check formatting, generated outputs, and CI results where applicable.
- Add repeatable regression tests for bugs. Prefer deterministic fixtures and mocks; do not turn a test into a destructive or live-device operation.
- State exactly what passed, what failed, what was skipped, and what remains unverified. A host test, mock, or emulator result is not proof of physical-device behavior.

## Automation and upstream work
- Put repeatable, deterministic checks in CI when practical, so supported builds and regressions do not depend on a person remembering to run them. Extend existing workflows rather than adding redundant jobs.
- When fixing a defect in an upstream dependency or forked project, inspect the current upstream implementation and contribution rules. Keep local changes separable, preserve attribution and license notices, and send a focused upstream fix or backport when it is useful and accepted by that project. Do not blindly merge upstream or overwrite project-specific work.

## Project-specific guidance
NineRiFt-Lite is a cross-platform Python/Kivy interface for supported Ninebot/Xiaomi scooters, with BLE, serial, TCP, firmware-download, and firmware-update paths.

- Keep transport, device protocol, UI, and firmware-update logic separated. Read the related `py9b` code and this repo's vendored copies before changing shared protocol behavior.
- Use deterministic fake devices and recorded protocol exchanges for CI. Real BLE/serial and firmware writes require explicit physical-device verification and must never be part of unattended tests.
- Firmware operations are only for devices the operator owns or is authorized to service. Verify exact model and firmware compatibility before enabling a write path.
