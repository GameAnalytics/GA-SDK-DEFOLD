# Contributing

This repository is the GameAnalytics SDK for the Defold game engine: a native extension (`gameanalytics/`) plus a Defold project around it, with a sample app in `main/` and unit tests in `test/`. Games pull in a tagged archive of this repository as a dependency. Only `gameanalytics/` is part of the extension.

## Where development happens

The SDK is developed in a private repository. Every release is published into this repository by a script, which replaces `gameanalytics/` and `README.md` and tags the release, so a change to either merged here directly is overwritten at the next release. The sample in `main/`, the tests in `test/`, CI and this file are maintained in this repository itself.

A pull request here is still the way to propose a change. The SDK team reviews it, carries an accepted change into the development repository, and it ships in the next release. A rejected pull request gets the reason.

## Reporting a bug

Open an issue with the bug report form. It asks for:

- the SDK version
- the platforms and OS versions
- the Defold version
- what happened, the steps to reproduce it, and what you expected instead
- the log with info logging turned on and the game keys removed

## Proposing a change

The sections below this one are the developer guide: the files, the dependencies, the tests, CI and the release steps. Read them first. In short:

- The Lua binding is `gameanalytics/src/gameanalytics.cpp`, the engine hooks are `gameanalytics/src/GADefold.cpp` and `GADefold.h`, the backends are under `gameanalytics/src/ga/` and the desktop HTTP client under `gameanalytics/src/http/`.
- The version is `#define VERSION` in `gameanalytics/src/gameanalytics.cpp`, plus the top entry of `README.md`'s changelog.
- The core SDKs are pinned in `dependencies.json` and installed by `download_dependencies.py`. The Android pin is repeated in `gameanalytics/manifests/android/build.gradle`.
- The unit tests in `test/` run through `bob.jar`, and `.github/workflows/ci.yml` runs them on every pull request. A pull request has to pass CI.

### Rules

A pull request that breaks one of these is sent back, whatever else it does well.

- A public function exists in every layer, on every platform. Where a platform can never support it, it is a documented no-op, never missing.
- Add only functions and options that exist in the [GameAnalytics API](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/open-source-sdks/cpp) and in the core SDK of every platform you wire them to. Keep the arguments' meaning and order.
- Enums match the core SDKs member for member, with the same values, in every layer.
- When you move one platform to a newer core SDK, check the other platforms for a newer release too. Look releases up, never work from memory.
- The version is one string in every location listed above. It is bumped at publish, never in a pull request here.
- Configuration functions take effect when called before initialize.
- Callbacks complete exactly once. Bad input never crashes the game: missing or wrong-typed arguments fall back to the same defaults on every platform.
- Tests come from the GameAnalytics API, not from the implementation. Never weaken or skip a test to get a green run.
- Nothing extra ships: the sample, the tests and CI stay outside `gameanalytics/`, and no new runtime dependency.
- No secrets. Never commit game keys, secret keys or signing material. Keys go in `game.project` or `ci-keys.settings` locally only.
- Docs, sample and tests change in the same pull request as the API: the `README.md` API reference, the sample in `main/` and the tests in `test/`.
- Write code, comments and pull request text with no internal names, internal links, people's details or credentials.
- The core SDKs are off limits, see below.

Rules specific to this repository:

- `gameanalytics/include/GAWrapper.h` and `gameanalytics/src/ga/` are vendored from the shared GameAnalytics C++ wrapper. Do not edit them here.
- `gameanalytics/lib/` and `gameanalytics/include/GameAnalytics/` are installed by `download_dependencies.py`. Change the pin in `dependencies.json` and run the script, never edit them by hand.
- Keep `gameanalytics/manifests/android/build.gradle` equal to `dependencies.json`, and keep its `play-services-appset` exclusion.
- `gameanalytics/lib/x86_64-win32` stays unchanged by the script until a static `/MT` Windows build is released. See the Windows section below.
- Keep `gameanalytics/src/ga/desktop/GALinuxCompat.cpp` while the Linux library needs a newer glibc than the Defold build server has.
- Per-platform flags go in `gameanalytics/ext.manifest`, not in the sources.
- Keep `test/test.settings` and `test/test.script`, or the engine crashes on exit while SDK threads still run.
- `DEFOLD_VERSION` in `.github/workflows/ci.yml` moves together with the Defold requirement in `README.md` and this file.

### The pull request

One change per pull request, with the code, tests, docs and changelog entry on the same branch. The template asks for:

- what changed and why
- a checklist of what you verified
- the commands you ran and their results, with a link to the CI run
- anything you could not verify, and why

## The core SDKs are off limits

This SDK is built on four core SDKs: the [C++ SDK](https://github.com/GameAnalytics/gameanalytics-sdk-cpp) on desktop, the [Android SDK](https://github.com/GameAnalytics/GA-SDK-ANDROID), the [iOS SDK](https://github.com/GameAnalytics/GA-SDK-IOS) and the [JavaScript SDK](https://github.com/GameAnalytics/GA-SDK-JAVASCRIPT) on web. Their binaries and source copies in this repository are never edited, and nothing here uses a private API of theirs.

If a change needs something a core SDK does not expose, such as a function, an enum value or a bug fix, open an issue in that core SDK's repository saying what you need, which platforms need it and why the public interface cannot do it today. Do not work around it here.

## Developing the SDK

[README.md](README.md) is the integration guide for games. This file covers working on the SDK itself.

The repository is both the extension (`gameanalytics/`, which games pull in as a dependency) and a Defold project around it: a sample app in `main/` and the unit tests in `test/`. Open `game.project` in the editor to run either.

### Files to update when the SDK interface changes
* `gameanalytics/src/gameanalytics.cpp`: the lua binding (`gameanalytics.*`)
* `gameanalytics/src/GADefold.cpp`, `GADefold.h`: picks the platform wrapper and hands it the engine (JavaVM, Activity, javascript bridge, and on desktop the HTTP service the SDK sends its requests through)
* `gameanalytics/src/http/`: the desktop HTTP client on the engine's HTTP service
* `test/test_gameanalytics.lua`: the unit tests for the lua binding
* `README.md`: the lua API and the `game.project` settings

`gameanalytics/include/GAWrapper.h`, `GAEnums.h` and `gameanalytics/src/ga/` are vendored from the shared GameAnalytics C++ wrapper. Change them there, not here.

### Supported platforms
arm64-ios (devices and the simulator), armv7-android, arm64-android, x86_64-macos, arm64-macos, x86_64-linux, x86_64-win32 and wasm-web. Defold 1.14 no longer builds 32-bit Windows, armv7 iOS or 32-bit macOS.

### Game keys
The repository ships without GameAnalytics keys. To run the sample or the end-to-end check, put the keys of a game of yours in the `[gameanalytics]` section of `game.project` (`game_key_<platform>`, `secret_key_<platform>`), and don't commit them.

## Updating the GameAnalytics SDK dependencies

The native SDKs are downloaded from their GitHub releases at the versions pinned in `dependencies.json`:

| Dependency | Installed into |
|---|---|
| [gameanalytics-sdk-cpp](https://github.com/GameAnalytics/gameanalytics-sdk-cpp/releases) (`static-no-deps`) | `gameanalytics/lib/{osx,x86_64-linux,x86_64-win32}`, `gameanalytics/include/GameAnalytics` |
| [GA-SDK-IOS](https://github.com/GameAnalytics/GA-SDK-IOS/releases) | `gameanalytics/lib/{arm64-ios,arm64_sim-ios}/GameAnalytics.framework`, `gameanalytics/manifests/ios/PrivacyInfo.xcprivacy` |
| [GA-SDK-ANDROID](https://github.com/GameAnalytics/GA-SDK-ANDROID/releases) | maven version in `gameanalytics/manifests/android/build.gradle` |
| [GA-SDK-JAVASCRIPT](https://github.com/GameAnalytics/GA-SDK-JAVASCRIPT/releases) | `gameanalytics/res/web/GameAnalytics.js` |

```
python3 download_dependencies.py                      # install the pinned versions
python3 download_dependencies.py --only GA-SDK-IOS    # install one dependency
python3 download_dependencies.py --check              # compare pinned versions with the latest releases
python3 download_dependencies.py --bump               # pin the latest releases, then install
```

Set `GITHUB_TOKEN` if `--check`/`--bump` hit the GitHub API rate limit.

### Desktop HTTP
The desktop libraries are the C++ SDK's `static-no-deps` builds, which have no HTTP client of their own: `gameanalytics/src/http/GAHttpClientDefold.cpp` sends the SDK's requests through the engine's HTTP service (`dmsdk/dlib/http.h`). So the extension needs no curl or OpenSSL, and requests use the engine's TLS and proxy handling.

### Windows
Defold links the static MSVC runtime (`/MT`). The released Windows libraries use the DLL runtime (`/MD`) and fail to link with a `RuntimeLibrary` mismatch. `download_dependencies.py` takes Windows from the `ga-sdk-static-mt` package once a release has one (gameanalytics-sdk-cpp branch `feature/windows-static-crt`), and leaves `gameanalytics/lib/x86_64-win32` alone until then.

The vendored `GameAnalytics.lib` is the `windows-2022-cl-Release-static-no_deps-mt` artifact of that branch's CI ([run 38399354704](https://github.com/GameAnalytics/gameanalytics-sdk-cpp/actions/runs/38399354704)): the v5.4.1 sources, built with `/MT` and asking the linker for lowercase Windows libraries (`wininet.lib`, `ws2_32.lib`), since the build server's file system is case sensitive.

### Android
`gameanalytics-android` is used without its `play-services-appset` dependency. The Defold build server fails to download the Google and androidx libraries it pulls in (the requests time out), so the build failed for every Android target. Without it:

* the App Set ID (`android_app_set_id`) is not sent; the SDK logs a caught `NoClassDefFoundError` and carries on
* error reporting (`gameanalytics.enable_error_reporting = 1`, off by default) needs `androidx.core`, which the game then has to get from another extension

A game that already has `play-services-appset` or `androidx.core` through another extension (ads, Firebase, ...) gets both back.

### Linux
The released Linux library is built against glibc 2.38+, which the Defold build server doesn't have. `gameanalytics/src/ga/desktop/GALinuxCompat.cpp` provides the missing `__isoc23_*` functions.

## Unit tests and CI

The unit tests in `test/` use [deftest](https://github.com/britzl/deftest) and cover the lua binding of the extension. `test/test.settings` swaps the bootstrap collection for the test runner, so the sample in `main/` stays the default.

After the unit tests, the same run does an end-to-end check against the GameAnalytics servers (`test/e2e.lua`): it initializes, waits up to 30s for the remote configs, sends one event of each type and waits for the event queue to send them. The run exits with 0 (passed), 1 (a unit test failed), 2 (the end-to-end check timed out) or 3 (it failed). Without game keys in `game.project` the end-to-end check is skipped and the run passes on the unit tests alone.

`.github/workflows/ci.yml` runs on every push to master and every pull request:

* **Unit tests:** bundles the tests for x86_64-linux and x86_64-win32 (headless) and wasm-web, and runs them. The keys for the end-to-end check come from the `GA_GAME_KEY` and `GA_SECRET_KEY` repository secrets, written to `ci-keys.settings` before the build; CI checks the SDK logged `Event queue: N events sent`, and retries a timeout up to 3 times. Pull requests from forks don't get the secrets, so they only run the unit tests. The web build runs in headless Chromium and `.github/scripts/run_web_tests.py` reads the results from the console.
* **Sample:** bundles the sample for x86_64-linux, x86_64-win32, macOS, wasm-web and Android, and uploads each bundle as an artifact. For arm64-ios it only builds the engine, since bundling needs signing.

The runner downloads `bob.jar` (about 230 MB) for the Defold version in `DEFOLD_VERSION` and caches it between runs. Native code is compiled on the Defold build server (`BUILD_SERVER`).

To run the tests locally (needs OpenJDK 25), use your own platform, e.g. `arm64-macos` on Apple Silicon:

```
java -jar bob.jar --platform arm64-macos --variant headless --archive --settings test/test.settings --bundle-output dist/test resolve build bundle
```

Then run the executable in `dist/test`. You can also open the project in the editor, set the bootstrap collection to `/test/test.collection`, and run it.

`test/test.script` replaces `os.exit` with `sys.exit` for deftest: `os.exit` kills the process without finalizing the extensions, and the engine crashes while the GameAnalytics SDK threads are still running.

## Releasing a new version

1. Pin the GameAnalytics SDK versions to ship in `dependencies.json` (`python3 download_dependencies.py --check` lists newer releases, `--bump` pins and installs them) and commit the libraries.
2. Set `#define VERSION` in `gameanalytics/src/gameanalytics.cpp`. It is sent with every event as the SDK version.
3. Add the entry under `<!--(CHANGELOG_TOP)-->` in `README.md`.
4. Merge to `master` and tag the commit with the version, e.g. `5.0.0`. Games reference the tag's archive in their `game.project` dependencies.
