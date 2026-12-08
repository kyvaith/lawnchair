# Lawnchair Drawerless contributor instructions

Keep fork features in Lawnchair's own layers where possible. Minimize changes to
the underlying Launcher3/AOSP code so future upstream migrations remain practical.
Native Deck is a model-backed drawerless mode; preserve its placement, folder and
profile behavior when changing it. Keep all existing launcher capabilities unless
the requested change explicitly alters one.

Use the checkout and working branch designated by the local project instructions.
Do not assume the upstream base branch contains the latest fork work. Inspect Git
status and preserve uncommitted changes before cleanup or switching checkouts.

## Local workspace

Keep source, task caches, tools, temporary work and outputs in one project
container under the user's personal folder. Do not create parallel clones in chat
folders, disk roots or another project's build directory. A path exception needs
a recorded, reproduced technical requirement; convenience is insufficient.

In the maintained Windows layout this checkout is `work/lawnchair`. Read the
container's `../../AGENTS.md` when present. Its sibling `../tooling/lawnchair-env.ps1`
sets process-local JDK, SDK, Gradle cache and Android user-home paths. Use
`../../outputs` for deliverables and `../../scratch/<task>` for temporary files.
Do not change other projects' global environment or stop their processes.

Retain the latest needed APK and its R8 mapping, public certificate and small
release metadata. Keep source history in Git instead of producing full source
archives after each task. Remove obsolete build outputs and task caches after
checking their purpose and active users. Remove linked worktrees through Git only
after checking local changes and submodules. Preserve tracked prebuilts, needed
SDK/JDK installations, signing material and active emulator data.

Do not rebuild solely to validate a cleanup. For code changes, run checks relevant
to the changed behavior and distinguish build/test results from actual device
verification. Never present old verification as a new run.

## Signing and publication

Follow `docs/fork-release.md`. The permanent private key and password stay outside
the source checkout and published artifacts. Never regenerate an existing release
identity. Commit and push only when requested, stage explicit paths, and exclude
credentials, local configuration, SDKs and generated packages. Do not force-push
or rewrite published history.
