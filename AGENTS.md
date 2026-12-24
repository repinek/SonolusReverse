# SonolusReverse AGENTS.md

SonolusReverse is a TypeScript mod for Sonolus built with Frida and `frida-il2cpp-bridge`.

## Project references

- See [README.md](README.md) for the project's scope and supported features.
- See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, building, npm commands, project structure, and the pull request process.

## Project structure

`index.ts` initializes the agent inside `Il2Cpp.perform()`.

### Engine

`src/engine` contains Unity and IL2CPP wrappers.

- Use `AssemblyHelper.ts` to access assembly images and register new ones when needed.
- Use `System.ts` to access common system types.
- Add Unity wrappers under `src/engine/wrappers`.

### Sonolus

`src/sonolus` contains Sonolus-specific hooks and wrappers.

#### Widget system

Keep wrappers aligned with Sonolus widget types.

- `Widget.ts` defines the base class. `NativeWidget.ts` and `CompositeWidget.ts` extend it.
- `ImgLblBtn.ts` shows how to wrap a button with an icon and a label.
- `Field.ts` defines the base field class. `BtnField.ts` shows a concrete field implementation.
- `SectionBase.ts` defines the base section class. `CustomSection.ts` shows how to wrap a custom section.
- `Rows.ts` shows how to wrap a layout that stacks child widgets vertically.

### Mod

`src/mod` contains mod features, configuration, localization, and mod UI.
Keep mod-specific behavior in `src/mod`.

- Use `Config.getRef()` for settings controls that bind directly to a persisted value. It returns a cached reactive reference and saves changes automatically.
- When adding a setting, update its default, parsing, and serialization in `Config.ts`. Use the default when an older config file is missing the new key or contains an invalid value.

## Dumping

- If a change depends on an IL2CPP type or method signature, check the local dump for the target Sonolus version.
- If the matching dump is missing, report the Sonolus version and the type or method you need to verify. Point to the project's dump instructions if available and continue with work that does not depend on the dump.
- Generate a dump only when explicitly requested.

## Сonventions

- Keep changes focused on the requested behavior. Follow the patterns in nearby code and reuse existing wrappers before adding new ones.
- Preserve existing settings and defaults unless the change explicitly requires different behavior.
- Keep unrelated refactors and formatting changes out of the diff.
- When changing a hook or wrapper, verify the class and method signature against the target Sonolus version. State what remains unverified if the matching runtime or dump is unavailable.
- See [CONTRIBUTING Hook note](CONTRIBUTING.md#hook-note)

## Local development files

Store local APKs and other development artifacts in `data/`.

## Verification

- Run `./node_modules/.bin/tsc --noEmit` for a TypeScript check when dependencies are available.
- `npm run lint` applies ESLint fixes. `npm run build:nobump` leaves the build counter alone and still runs Prettier in write mode. Check the diff after running either command.
- Ask a maintainer to test hook and UI changes on a device running the target Sonolus version. Include the steps to follow and the expected result. Mark device verification as pending until the maintainer reports the outcome.
- See all npm commands in [CONTRIBUTING.md](CONTRIBUTING.md).
