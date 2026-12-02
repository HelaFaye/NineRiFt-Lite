# AGENTS.md

These shared rules apply throughout this repository. Read any more-specific nested AGENTS.md files: they add or specialize rules for their subtree. Follow the repository's CONTRIBUTING, security, build, and test documentation as well; this file does not replace them.

## 1. Establish the real state first
- Read this file, the README, relevant architecture/design docs, contribution instructions, build/test instructions, and the source involved. Trace the actual call path, data flow, ownership boundaries, and external contracts before editing.
- Inspect the active branch, tracking/upstream refs, recent commits, worktree status, staged/unstaged diffs, untracked files, relevant generated/ignored files, remotes, and submodules. Do not assume the default branch is the working branch.
- Preserve existing user work. Never reset, clean, force-checkout, force-push, or overwrite changes to make the worktree convenient. Do not silently stash, discard, or rewrite another contributor's work. Fetching references does not authorize merging or rebasing.
- Confirm the actual source revision, dependency version, generated artifact, target architecture, device/board revision, game/ROM revision, and runtime configuration. Treat stale notes, filenames, branch names, chat summaries, and third-party claims as leads to verify.

## 2. Make evidence-led, reviewable changes
- Prefer the smallest change that fixes a demonstrated problem. Follow existing architecture, APIs, naming, formatting, memory, timing, and compatibility constraints. Avoid speculative abstractions and unrelated cleanup.
- Do not invent measurements, pinouts, register meanings, protocol behavior, supported versions, or performance results. Distinguish source-backed facts, direct measurements, derived calculations, estimates, hypotheses, and plans.
- Preserve existing behavior unless a deliberate compatibility change is required. Before changing file formats, wire protocols, APIs, binary layouts, persistent data, or cross-repository contracts, identify every relevant consumer and migration/compatibility consequence.
- Add focused regression coverage for confirmed bugs. Keep unrelated refactors separate so failures and review scope remain clear.

## 3. Keep plans, progress, and handoffs current
- For substantial or multi-step work, first read the existing plan, progress/status log, decisions, and handoff. Continue the established records rather than creating competing documents.
- Update the plan when priorities, dependencies, scope, or sequencing change. Update progress as meaningful findings and verification arrive. At the end of each work session/turn that advances the project, update relevant progress and handoff records.
- Record dates, changes and rationale, exact files/commits, commands and CI run links, observed results, unresolved questions, and what remains unverified.
- Make handoffs independently actionable without chat history: current branch/ref and commit, worktree caveats, authoritative docs, verified facts, failed/blocked checks, artifact/log locations, risks, and ordered next steps.
- Do not create plan/progress/handoff documents for every trivial edit. Reuse the existing structure and keep README, roadmap, issues, plan, progress, and handoff status consistent.

## 4. Verify the actual target
- Identify the intended architecture, OS, toolchain, SDK/framework, board/device revision, runtime, and configuration before choosing verification. Run the narrowest relevant test first, then broader build/integration checks affected by the change.
- Inspect test output and exit status. Run applicable formatting, lint, static analysis, sanitizers, unit/integration tests, packaging, generated-file checks, and diff/whitespace checks.
- Use the most accurate emulator available for the actual target when it models the required hardware/peripherals. Prefer fidelity over raw speed; optimize runtime after selecting a sufficiently faithful model. Prefer tests that run the real target firmware/software image over host-only approximations when supported.
- For ESP32 firmware, use qemu_esp32 for ESP32-S3 and ESP32-C5 boot/peripheral/integration tests when its SoC, board, and peripheral models cover the path. Preserve chip-specific differences; one variant's model does not prove another.
- For GBA software, use mGBA or another validated GBA emulator for gameplay/reference behavior. For other non-native targets, select an emulator that models the actual architecture and peripherals; do not use an unrelated emulator merely because it is available.
- A host build, x86-64 CI run, mock, simulator, emulator, static analysis result, or PCB ERC/DRC pass proves only what that method covers. Use physical hardware for electrical, analog, RF, thermal, acoustic, mechanical, sensor-accuracy, and timing behavior not faithfully modeled.
- Report exactly what passed, failed, was skipped, and remains unverified. A successful compile is not proof of runtime behavior, compatibility, safety, or performance.

## 5. Integrate CI into the existing workflow
- Put deterministic, repeatable checks in CI where practical. **Before adding a workflow file, inspect the existing .github/workflows directory and its triggers, jobs, matrices, permissions, and reusable workflows.**
- When an existing workflow has the appropriate trigger and purpose, integrate the new check as a step, job, matrix entry, or reusable-workflow call there. Do not create a second workflow that duplicates its trigger or repeats setup/build/test work.
- Add a separate workflow only when it has a genuinely distinct trigger, permission boundary, schedule, runtime/isolation requirement, or lifecycle that makes integration into the existing workflow materially worse. Document that reason.
- Add regression tests and CI coverage for reproducible defects. Use fixtures/mocks for external services and hardware in routine CI; do not make workflows depend on live third-party endpoints or destructive device operations.
- For targets unavailable on standard x86-64 runners, use the appropriate emulator, cross-toolchain, container, or correctly configured self-hosted runner. State the limits of that lane. Keep hardware-dependent and long-running performance tests separate from fast regression gates.
- Verify the resulting workflow on the actual PR/branch head and inspect logs/artifacts. A workflow file existing or a job being queued is not a passing test. Consider scheduled dependency-drift checks when they produce actionable results rather than noise.

## 6. Review upstream and dependencies regularly
This applies to forks and to copied/vendored code, submodules, patches, generated code, and dependencies whose behavior/API materially affects this project.
- At least monthly while an integration is active, and before releases or major integration work, check its authoritative upstream for relevant commits, supported branches, tags/releases, changelogs, compatibility notes, security advisories, and fixes for locally known issues.
- When starting work that touches an upstream-derived component, check again instead of relying on the monthly review. Compare the exact local pinned/vendor/submodule revision with the relevant upstream revision. Verify the real source repository and fork parent; do not assume an origin URL or similarly named project is authoritative.
- Record the date, upstream repository and exact refs/versions inspected, meaningful changes, and whether each was adopted, deferred, or rejected with a reason. Use existing dependency/plan/progress/handoff records; create a separate tracker only when useful.
- Do not blindly merge or update to latest. Preserve local adaptations and patch provenance, review diffs and API/ABI changes, retain intentional pins, and adopt changes in focused, reversible units. Explain why a newer version is not yet validated or safe.
- After adopting an update, run the upstream component's relevant tests plus this repository's integration/regression checks. Recheck licensing, attribution, and security implications.
- Contribute generally useful fixes to the project that owns the defect when appropriate. Record upstream issues/PRs/commits and local backports/adaptations; do not leave useful fixes as unexplained private divergence.

## 7. Preserve provenance and safety
- For technical claims, retain useful provenance: source repository/path and commit/release, datasheet revision/page/table, firmware/model hash, tool version, measurement setup, and reproducible command. Include units and uncertainty where relevant.
- Keep raw observations separate from interpretation. Preserve negative results and contradictions; resolve them or label them unresolved rather than silently selecting the convenient result.
- Do not commit credentials, tokens, private keys, proprietary firmware/BIOS, copyrighted ROMs/assets, private device data, or generated artifacts prohibited by project policy. Use synthetic fixtures or documented local inputs where possible.
- Default physical/destructive operations to read-only and simulation. Require explicit authorization for flashing, writes, calibration, high-current tests, or other risky/irreversible actions; document the exact target, operation, safe state, and recovery path.
- Review the final diff, generated files, worktree status, and relevant test results before describing the outcome. Be precise about evidence and limitations.

## 8. Terminal and Git discipline
- Prefer short, sequential terminal commands with visible output and clear failure points. Avoid hiding multiple steps in opaque shell chains.
- Do not switch branches, merge, rebase, commit, or push unless the task and repository workflow call for it. Never force-push shared history. Follow the repository's contribution process.
- Verify command paths, capitalization, options, branch names, and tool versions in the current checkout before relying on them.

## Project-specific rules

NineRiFt-Lite is a cross-platform Python/Kivy interface for supported Ninebot/Xiaomi scooters, with BLE, serial, TCP, firmware-download, and firmware-update paths.

- Keep transport, device protocol, UI, and firmware-update logic separated. Read the related `py9b` code and this repo's vendored copies before changing shared protocol behavior.
- Use deterministic fake devices and recorded protocol exchanges for CI. Real BLE/serial and firmware writes require explicit physical-device verification and must never be part of unattended tests.
- Firmware operations are only for devices the operator owns or is authorized to service. Verify exact model and firmware compatibility before enabling a write path.

## Upstream and dependency scope

This application contains/adapts scooter protocol code and may share code with HelaFaye/py9b. Compare any vendored or copied protocol implementation with its source before changing it; review BLE libraries and Kivy dependencies.
