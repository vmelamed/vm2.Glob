# Changelog

## v3.2.3-preview.5 - 2026-12-31

### Internal

DevOps changes only.
## v3.2.3-preview.4 - 2026-12-20

### Internal

- sync the shared files with vm2.Templates

## v3.2.3-preview.3 - 2026-12-07

### Internal

- add warning that 'global.json' must not contain comments or trailing commas.

## v3.2.3-preview.2 - 2026-12-05

### Fixed

- change AutoMerge.yaml 'on:' from 'pull_request_target' to 'pull_request'

## v3.2.3-preview.1 - 2026-12-01

### Internal

- update .gitignore

## v3.2.2 - 2026-12-01

See prereleases below.

## v3.2.2-preview.8 - 2026-12-01

### Internal

- diff-shared
- update CLOUDE.md
- diff-shared
- diff-share and update lock-files

## v3.2.2-preview.7 - 2026-10-25

### Fixed

- remove remove_traps

## v3.2.2-preview.6 - 2026-10-22

### Fixed

- instead of examples/*.lock.json -> examples/packages.lock.json

## v3.2.2-preview.5 - 2026-10-19

### Internal

DevOps changes only.
## v3.2.2-preview.4 - 2026-10-15

### Internal

- update NuGet package versions in Directory.Packages.props
- upgrade .NET SDK to 10.0.402
- update lock files

## v3.2.2-preview.3 - 2026-10-12

### Internal

- diff-shared CONVENTIONS.md

## v3.2.2-preview.2 - 2026-10-07

### Internal

- update NuGet package versions in Directory.Packages.props

## v3.2.2-preview.1 - 2026-10-07

### Internal

- promote to stable v3.2.1
- update changelog for v3.2.1
- update NuGet package versions in Directory.Packages.props

## v3.2.1 - 2026-10-05

See prereleases below.

## v3.2.1-preview.2 - 2026-10-05

### Internal

- diff-shared

## v3.2.1-preview.1 - 2026-10-05

### Fixed

- change the MinVerDefaultPreReleaseIdentifiers to preview.0; separate artifacts output layout settings with a comment
- remove PackageOutputPath from GlobTool.csproj
- add --gh-escape option to dump_vars in workflow files
- remove gh_escape usage in workflows and update instructions for Copilot

### Internal

- promote to stable v3.2.0
- update changelog for v3.2.0
- update action override for .gitignore to 'ask to merge'
- enhance conventions for instance and extension methods
- update conventions to include interface honesty and AI co-authorship guidelines
- enhance conventions for AI coding assistants and testing requirements
- Update package dependencies to version 10.0.10 for Microsoft.Extensions.* and related libraries; upgrade Microsoft.Testing.Extensions to version 2.3.3; adjust System.IO.Hashing to version 10.0.10; ensure compatibility across all transitive dependencies.
- remove unused package-projects-len output from workflows
- update package versions for System.CommandLine, Microsoft.Testing.Extensions.CodeCoverage, NSubstitute, and vm2.TestUtilities
- drop UTF-8 BOM from *.cs files; standardize on charset = utf-8
- update changelog for v3.2.1-preview.1

## v3.2.1-preview.1 - 2026-10-05

### Fixed

- change the MinVerDefaultPreReleaseIdentifiers to preview.0; separate artifacts output layout settings with a comment
- remove PackageOutputPath from GlobTool.csproj
- add --gh-escape option to dump_vars in workflow files
- remove gh_escape usage in workflows and update instructions for Copilot

### Internal

- promote to stable v3.2.0
- update changelog for v3.2.0
- update action override for .gitignore to 'ask to merge'
- enhance conventions for instance and extension methods
- update conventions to include interface honesty and AI co-authorship guidelines
- enhance conventions for AI coding assistants and testing requirements
- Update package dependencies to version 10.0.10 for Microsoft.Extensions.* and related libraries; upgrade Microsoft.Testing.Extensions to version 2.3.3; adjust System.IO.Hashing to version 10.0.10; ensure compatibility across all transitive dependencies.
- remove unused package-projects-len output from workflows
- update package versions for System.CommandLine, Microsoft.Testing.Extensions.CodeCoverage, NSubstitute, and vm2.TestUtilities
- drop UTF-8 BOM from *.cs files; standardize on charset = utf-8

## v3.2.0 - 2026-07-01

See prereleases below.

## v3.2.0-preview.2 - 2026-07-01

### Internal

- change `.github/copilot-instructions.md` to refer to both `CONVENTIONS.md` AND to `../CLAUDE.md`
- update conventions to include `<Using Include="..." />` for implicit usings in project files
- update Copilot instructions for vm2.Glob and improve comments in BenchmarkBase.cs

## v3.2.0-preview.1 - 2026-06-26

### Added

- rename the workflow that refreshes the NuGet lock files on schedule

### Fixed

- update conventions for async handling and error management
- recreate benchmark glob enumerators per invocation

### Internal

- sync, no code changes
- Bump the minor-and-patch group with 3 updates
- sync CONVENTIONS.md
- update dependencies
- Bump the minor-and-patch group with 1 update
- Refactor dependency management and clean up using directives
- remove [NotNull] attribute from method parameters for consistency
- update vm2.TestUtilities to version 2.1.3 and add dependencies for Microsoft.Extensions.DependencyInjection and Microsoft.Extensions.Logging
- document fresh benchmark enumerator context
- update .gitignore and add diff-shared configuration for merge tools

## v3.1.2-preview.1 - 2026-06-11

### Internal

- promote to stable v3.1.1
- update changelog for v3.1.1
- update cache-pattern description for clarity

## v3.1.1 - 2026-06-11

See prereleases below.

## v3.1.1-preview.2 - 2026-06-11

### Fixed

- refactor TdfStrategyTest method for clarity and structure

### Internal

- standardize operations per invoke in benchmarks and update .gitignore
- update vm2.TestUtilities to version 2.1.1
- rename variables `a` with `suppressOptimizationDiscard` in benchmark tests
- changed comments and UI for clarity

## v3.1.1-preview.1 - 2026-06-09

### Internal

- promote to stable v3.1.0
- update changelog for v3.1.0
- update dependencies

## v3.1.0 - 2026-06-09

See prereleases below.

## v3.1.0-preview.2 - 2026-06-09

### Added

- add null checks for path parameters in FileSystem and GlobEnumerator classes

### Fixed

- broken test messages

### Internal

- enhance error handling in SpanReader and add tests for negative size

## v3.1.0-preview.1 - 2026-06-09

### Added

- add max generation collection thresholds to CI environment variables

### Internal

- promote to stable v3.0.1
- update changelog for v3.0.1
- Bump the minor-and-patch group with 1 update
- update vm2.TestUtilities to version 2.1.0
- update vm2.TestUtilities to version 2.1.0

## v3.0.1 - 2026-06-05

See prereleases below.

## v3.0.1-preview.1 - 2026-06-05

### Fixed

- update .gitattributes for consistent line endings and add AOT guidelines to conventions
- update dependencies in lock files
- clarify comment in .gitattributes for text file normalization
- streamline the dev. environment for multi-OS/multi-IDE and for consistent configuration of AI
- correct AoT enablement in v3.0.0-preview.1 section
- update commit prefix for git-cliff to include 'tests' and adjust documentation
- remove trailing newline from file header template

### Internal

- diff-shared.sh
- change "test/" to "tests/"
- update dependencies
- update changelog for v3.0.0

## v3.0.0 - 2026-05-29

See prereleases below.

## v3.0.0-preview.1 - 2026-05-28

### Fixed

- enable AoT, refactor Directory.Build.props
- update benchmark file references to use new naming conventions

### Internal

- package dependencies and update project references
- clean up usings
- **BREAKING:** renamed namespaces to follow the convention
- renamed test/ to tests/ for consistency

## v2.1.2-preview.1 - 2026-05-21

### Internal

- promote to stable v2.1.1
- update changelog for v2.1.1
- fix typos in conventions and CI warning message

## v2.1.1 - 2026-05-21

See prereleases below.

## v2.1.1-preview.1 - 2026-05-21

### Internal

- promote to stable v2.1.0
- update changelog for v2.1.0
- sync with diff-shared.sh
- update vm2.TestUtilities to version 1.5.1
- update vm2.TestUtilities to version 1.5.1 in package locks
- fix typo in conventions for merge or copy action description

## v2.1.0 - 2026-05-20

See prereleases below.

## v2.1.0-preview.1 - 2026-05-20

### Added

- add telemetry opt-out and first-time experience skip for .NET CLI
- add NSubstitute package references to test projects

### Fixed

- update test fixtures to handle broken C# Dev Kit and add IDisposable implementation

### Internal

- sync with diff-shared
- Bump the minor-and-patch group with 15 updates
- update project dependencies and configurations
- update package dependencies and add Copilot guidance
- update Copilot instructions and refactor test fixture setup

## v2.0.3-preview.1 - 2026-04-30

### Internal

- promote to stable v2.0.2
- update changelog for v2.0.2

## v2.0.2 - 2026-04-30

See prereleases below.

## v2.0.2-preview.4 - 2026-04-30

### Fixed

- commit prefix

### Internal

- Bump the minor-and-patch group with 1 update
- addressed copilot comments
- Bump the minor-and-patch group with 1 update
- dotnet restore --force-evaluate

### deps

- Bump the minor-and-patch group with 1 update

## v2.0.2-preview.3 - 2026-04-24

### Fixed

- adjust trim setting in changelog files for consistent formatting

### Internal

- clean-up changelog formatting

## v2.0.2-preview.2 - 2026-04-22

### Fixed

- correct invalid prerelease version headers in CHANGELOG

## v2.0.2-preview.1 - 2026-04-22

### Internal

- diff-shared

## v2.0.1 - 2026-04-14

See prereleases below.

## v2.0.1-preview.8 - 2026-04-14

### Internal

- update vm2.TestUtilities to 1.4.3; adjust changelog header formatting
- refresh lock files for vm2.TestUtilities 1.4.3

## v2.0.1-preview.7 - 2026-04-14

### Internal

- bump vm2.TestUtilities to 1.4.2 and align changelog parser
- update tag pattern in changelog configuration for semantic versioning
- update .gitattributes and add support for .slnx files; enhance Prerelease workflow with CHANGELOG reminder; modify changelog parsers for documentation messages; add PULL_REQUEST_TEMPLATE and .gitmessage for commit guidelines

### deps

- Bump the minor-and-patch group with 1 update

## v2.0.1-preview.6 - 2026-04-13

### Internal

- update changelog formatting and correct commit prefix for git-cliff

## v2.0.1-preview.5 - 2026-04-12

### Internal

- correct validation command in codecov.yaml and update source pattern in coverage.settings.xml
- collapse YAML block scalar in CI.yaml preprocessor description

## v2.0.1-preview.4 - 2026-04-11

### Internal

- update vm2.TestUtilities package version to 1.4.0 and refactor the test classes to inherit from TestBase

## v2.0.1-preview.3 - 2026-04-10

### Internal

- update changelog formatting and improve commit grouping in cliff.prerelease.toml

## v2.0.1-preview.2 - 2026-04-10

### Fixed

- update commit parsers in changelog configuration for improved categorization
- update .gitignore to include VS Code configuration files
- Update copyright year in all source files from 2025 to 2025-2026
- add missing global using directive for System.Text
- remove unused attributes from benchmark classes
- update workflow variables to provide default values for SAVE_PACKAGE_ARTIFACTS
- add missing attributes for JSON and Markdown export in BenchmarkBase
- update CI and Prerelease workflows to set default values for RESET_BENCHMARK_THRESHOLDS and VERBOSE variables; update package
  versions in lock files
- update DisableTestingPlatformServerCapability condition for Visual Studio builds
- update vm2.TestUtilities version to 1.3.1 in package lock files
- correct casing of 'items' in solution folder name
- curate CHANGELOG and fix git-cliff template for v2.x

### Internal

- update package versions in packages.lock.json and global.json to 10.0.5
- diff-shared

## v2.0.1-preview.1 - 2026-03-25

### Internal

- Update changelog entries for v2.0.0-preview.1 and v2.0.0-preview.2

## v2.0.0 - 2026-03-24

See prereleases below.

## v2.0.0-preview.2 - 2026-03-24

### Internal

- Update GitHub Actions workflows to use environment variables directly

## v2.0.0-preview.1 - 2026-03-24

### Changed

- **BREAKING:** Removed `GlobEnumeratorBuilder.Build()` method
- **BREAKING:** `FileSystem` is now sealed
- Refactor `Deque` implementation to use `LinkedList<T>`
- Improve `GlobEnumerator` for better performance and clarity

### Fixed

- Fix insufficient buffer when replacement text is larger than destination span
- Add `--suppress-optimization-validator` option requiring high process priority

### Internal

- Update CI workflows, Dependabot config, and package dependencies
- Add CI gate job, benchmark threshold reset, and various workflow improvements

## v1.0.0 - 2026-02-18

Initial stable release.

## Usage Notes

> [!TIP] Be disciplined with your commit messages and let git-cliff do the work of updating this file.
>
> **Added:**
>
> - add new features here
> - commit prefix for git-cliff: `feat:`
>
> **Changed:**
>
> - add behavior changes here
> - commit prefix for git-cliff: `refactor:`
>
> **Fixed:**
>
> - add bug fixes here
> - commit prefix for git-cliff: `fix:`
>
> **Performance**
>
> - add performance improvements here
> - commit prefix for git-cliff: `perf:`
>
> **Removed**
>
> - add removed/obsolete items here
> - commit prefix for git-cliff: `revert:`
>
> **Security**
>
> - add security-related changes here
> - commit prefix for git-cliff: `security:`
>
> **Internal**
>
> - add internal changes here
> - commit prefix for git-cliff: `refactor:`, `doc:`, `docs:`, `style:`, `test:`, `tests:`, `chore:`, `ci:`, `build:`
>

## References

This format follows:

- [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
- [Semantic Versioning](https://semver.org/)
- Version numbers are produced by [MinVer](./ReleaseProcess.md) from Git tags.
