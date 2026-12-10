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

## How the protection works

See "How the protection works" in [OneLauncherSandboxed's CLAUDE.md](https://github.com/dxxxxy/OneLauncherSandboxed/blob/main/CLAUDE.md) for the launcher's side.

### Sandbox

The game sees only its own instance folder, so a native file dialog it opens can't show the user's files. `OneClientDialogs` has the launcher open the dialog instead:

1. `TinyFdHolder` loads the native dialogs (TinyFD) and passes them through `OneClientDialogs.wrap`.
2. `wrap` returns them unchanged unless the game was started with `-Doneclient.sandboxed=true` **and** the launcher's API says it's sandboxed. If the property is set but the API is missing, it logs a warning and keeps the native dialogs.
3. Open, save and folder pickers run in the launcher, outside the sandbox. For a picked file the game gets a copy inside its instance, never access to the original's folder.

Details to keep:

- Filters are passed as `description|*.png;*.jpg`.
- The multi-file picker returns at most one file, because the launcher's picks one.
- If the launcher's picker fails, the result is the same as cancelling.
- Message boxes and notifications stay native.

### Tokens

The launcher gives the game a random fake Minecraft token and adds the real one to requests outside the game. OneConfig doesn't handle tokens, and the fork changes nothing for them. Keep it that way: nothing here should read the session token or the launcher's account files.

## Updating and releasing

- **Updating:** `git fetch upstream`, merge `upstream/v1` into `v1` (don't rebase), push.
- **Releasing** is automatic: after a green build on `v1`, `sandboxed-release.yml` publishes `v<version>` if it isn't out yet. Versions are Polyfrost's, so don't bump `version` in `gradle.properties`; fixes made only here wait for Polyfrost's next version.
- A release holds the jars and `builds.json`. OneLauncherSandboxed's bundles read the latest one, so **deleting it or its files breaks installs**.
- The release workflow expects jars named `OneConfig-<mc>-<loader>-<version>.jar`.
- Crowdin is disabled in the repo settings.
