# OneConfigSandboxed

A fork of [Polyfrost/OneConfig](https://github.com/Polyfrost/OneConfig), a config library for Minecraft mods, whose file pickers work inside [OneLauncherSandboxed](https://github.com/dxxxxy/OneLauncherSandboxed)'s sandbox. Outside the sandbox it should behave exactly like upstream.

The default branch is `v1`, not `main`.

## Commands

CI uses JDK 25. Use `./gradlew` from Git Bash.

- Build the modules: `./gradlew -p modules assemble`
- Test and lint them: `./gradlew -p modules check`
- Build the mod for one version: `./gradlew :minecraft:26.3-fabric:assemble` (the jar lands in `minecraft/versions/26.3-fabric/build/dist`)
- Check it: `./gradlew :minecraft:26.3-fabric:check`
- Lint the build scripts: `./gradlew :buildSrc:detekt`
- Versions built: 1.8.9 (`1.8.9-ornithe`); 1.21.1, 1.21.11, 26.1, 26.2, 26.3 and 26.4 (`<version>-fabric`).

`modules/` is the library, which doesn't depend on a Minecraft version; `minecraft/` is the mod, built per version with Stonecutter.

## Rules

- Small commits, [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Push to `v1`. **Never push `feat/unparalleled-security`**: it's the head of a pull request to Polyfrost. Don't open PRs to them either; they don't accept fully AI-written ones.
- Keep differences from upstream small: every edit to Polyfrost's code is a merge conflict later.
- Don't break the public API: other mods build against it.
- New source files need the license header in `FILEHEADER`.

## What the fork changes

Both in `modules/ui/src/main/java/org/polyfrost/oneconfig/api/ui/v1/api`:

- `OneClientDialogs.java`: file and folder pickers through the launcher. The launcher's Java agent puts `org.polyfrost.oneclient.agent.api.OneClientSandbox` on the boot class path, and it's reached only by reflection, because other launchers don't have it. That API lives in OneLauncherSandboxed, in `packages/oneclient_broker/agent`, so changing it means changing both repos.
- `TinyFdHolder.java`: wraps the native dialogs with it. Outside the sandbox the native dialogs are used as they are.

## Updating and releasing

- **Updating:** `git fetch upstream`, merge `upstream/v1` into `v1` (don't rebase), push.
- **Releasing** is automatic: after a green build on `v1`, `sandboxed-release.yml` publishes `v<version>` if it isn't out yet. Versions are Polyfrost's, so don't bump `version` in `gradle.properties`; fixes made only here wait for Polyfrost's next version.
- A release holds the jars and `builds.json`. OneLauncherSandboxed's bundles read the latest one, so **deleting it or its files breaks installs**.
- The release workflow expects jars named `OneConfig-<mc>-<loader>-<version>.jar`.
- Crowdin is disabled in the repo settings.
