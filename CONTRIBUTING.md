# Contributing to ThreadHaul

Thanks for your interest in improving ThreadHaul. Bug reports, ideas and pull requests are all welcome.

## Getting started

1. Install Visual Studio 2022 or later with the **Desktop development with C++** workload. It includes CMake.
2. Clone the repository and build:

   ```powershell
   cmake --preset windows-msvc
   cmake --build --preset release
   ctest --preset release
   ```

   Without CMake, `build.cmd test` builds everything with MSVC directly and runs the tests.
3. Try your change in console mode (no installation needed):

   ```powershell
   .\out\build\bin\Release\ThreadHaulDaemon.exe --console --allow-unelevated
   ```

## Pull requests

- Keep each pull request focused on one change.
- Add or update unit tests in `tests/` for any behaviour you change. The suites are plain C++ with no framework: a check is one `Check(condition, test, message)` call.
- The build must stay warning-free (`/W3`), and CI must pass.
- If you change a command, configuration key, log field or API endpoint, update `README.md` and add a line under **Unreleased** in `CHANGELOG.md`.
- Follow the existing style: C++17, the Win32 API, RAII for handles where practical, `snake_case` JSON field names, and no new third-party dependencies without discussion first.

## Code layout

| Folder | Contents |
|---|---|
| `src/actuator` | Per-process state machine; priority and thread control |
| `src/telemetry` | Process discovery, CPU/memory/I-O sampling, safety classification, predictive and auto-protect policies |
| `src/config` | `config.json` parsing and validation |
| `src/logging` | JSON Lines logger and Windows Event Log writer |
| `src/service` | Service core: poll loop, control pipe, dashboard server, alerts, coordination, auto-protect |
| `src/controller` | Central controller for multi-server deployments |
| `src/common`, `src/platform/linux` | Shared helpers; Linux platform layer |
| `web` | Dashboard and fleet front ends (no build step) |
| `tests` | Unit tests |
| `tools` | Test workloads and the log viewer |
| `scripts`, `installer`, `packaging` | Install scripts, MSI definition, Linux packages |

## Releasing (maintainers)

1. Set the version in `CMakeLists.txt`, and move the **Unreleased** entries in `CHANGELOG.md` under a heading for it. The release notes come from that section.
2. Push a tag such as `v2.3.0` on `main`. The release workflow builds, tests and publishes the packages.
3. Run `scripts\winget-manifest.ps1 -Version <x.y.z>` and submit the generated manifests to [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs). The script checks the MSI against the release's SHA-256 file and runs `winget validate`.

**Code signing setup.** Once the SignPath project is approved:
1. In SignPath, create two artifact configurations in the project. Name them `executables` (a zip file containing `*.exe` PE files) and `msi` (an MSI file). Use one signing policy, for example `release-signing`, linked to the GitHub trusted build system.
2. In the GitHub repository settings, add the secret `SIGNPATH_API_TOKEN`. Add the variables `SIGNPATH_ORGANIZATION_ID`, `SIGNPATH_PROJECT_SLUG` and `SIGNPATH_POLICY_SLUG`.
3. Push a version tag. The release workflow signs the executables, builds the MSI from them, signs the MSI, checks every signature, and publishes.

## Reporting security issues

Please don't open a public issue for security problems. See [SECURITY.md](SECURITY.md).
