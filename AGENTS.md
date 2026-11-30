# AGENTS.md

This file provides guidance to AI coding agents (including Claude Code, OpenAI Codex, OpenCode, and other compatible agents) when working with code in this repository.

It take precedence over the global or profile rules where they conflict (see "Overrides").

## What this is

.NET 11 console app (`EditorConfigGenerator.slnx`, one project). It reads its own `PackageReference` analyzer packages, loads their DLLs from `~/.nuget/packages`, reflects each `DiagnosticAnalyzer`'s `SupportedDiagnostics`, and writes an `.editorconfig` listing every rule with an explicit severity. A GitHub Actions workflow publishes that file as a release.

## Layout

| Path | Role |
| --- | --- |
| `EditorConfigGenerator/Program.cs` | Top-level statements: build `Parser`, write `Constants.OutputFilename` |
| `EditorConfigGenerator/Parser.cs` | Loads assemblies (`AssemblyLoadContext`), assigns severities |
| `EditorConfigGenerator/Helpers.cs` | Package/DLL discovery, analyzer instantiation (AutoFixture), rule extraction |
| `EditorConfigGenerator/Constants.cs` | All literals and the rule-ID lists |
| `EditorConfigGenerator/Rule.cs`, `VoidSpecimenContext.cs` | Rule model, AutoFixture helper |
| `.editorconfig` (repo root) | The generator's output, copied here manually. Also governs this project's own build |
| `.github/workflows/release.yml` | Build, generate, tag, release the generated `.editorconfig` on every push to `main` |

## Commands

```bash
dotnet build
cd EditorConfigGenerator/bin/Debug/net11.0 && dotnet EditorConfigGenerator.dll
```

- Run from `bin/Debug/net11.0`. The project folder is found via `Constants.RelativeWindowsPath` / `RelativeNonWindowsPath` (`../../..`) from the working directory. `dotnet run` from the project folder silently writes an empty `.editorconfig`.
- Build **Debug**, not Release. `DocumentationFile` is only set for Debug and the doc-file analyzers must pass (the workflow does the same).
- There are no tests. Verify by building with 0 errors and 0 warnings, running the generator, and checking the output is non-empty (about 10,800 lines) and that its first 74 lines match `OutputFileHeader`.

## Build is strict

`TreatWarningsAsErrors`, `AnalysisMode=All` and eight analyzers (Meziantou, Roslynator, Sonar, StyleCop, CodeStyle, NetAnalyzers, SecurityCodeScan) run in the build, with every rule at `error` except those in `Constants.NoneIds` / `WarningIds`. Fix the code to satisfy the rule. Do not use `[SuppressMessage]` or `#pragma`: `S1309` ("Do not suppress issues") is an error.

Rules that surprise people here:

- `RCS1078` with `roslynator_empty_string_style = field` requires `string.Empty`, not `""`.
- `IDE0007`/`IDE0008` follow `csharp_style_var_*`: `var` only when the type is apparent (`new`, casts), explicit type otherwise.
- Static readonly fields are PascalCase; private instance fields are `_camelCase`.
- `MA0217`: lambdas that capture nothing must be `static`.
- One `return` per method, including `void` methods (no early `return;`). `RCS1208` ("Reduce 'if' nesting") stays on and flags a `void` method whose last statement is an `if`; return the computed value or list instead (see `Parser.GetRuleLines`, `Helpers.CreateTypeRules`). Keep nesting within `S134` (3 levels).
- `S3011`/`S3885`: no `BindingFlags.NonPublic`, no `Assembly.LoadFrom` (use `AssemblyLoadContext.Default.LoadFromAssemblyPath`).
- `S1192`: a literal repeated 3+ times becomes a constant (e.g. `Constants.SectionSeparator`).
- Public-facing members need XML docs, and every file starts with the copyright header block (company `RS`). Match the existing files.
- `SX1412`: files are UTF-8 **without** BOM (the opposite `SA1412` is in `Constants.NoneIds`; the header sets `charset = utf-8`). Visual Studio can re-add a BOM when it saves.

## The bootstrap trap

The repo-root `.editorconfig` is both generator output and the config this project is compiled under. After changing `NoneIds`, `WarningIds`, `DeprecatedTitlePatterns` or the header, the committed file is stale and can fail the build (for example `CS8933` in `obj/`). To recover:

1. `dotnet build -p:RunAnalyzers=false -p:EnforceCodeStyleInBuild=false`
2. Run the generator from `bin/Debug/net11.0`.
3. Copy the generated file over the root `.editorconfig` (the file is generator output; do not hand-edit it). The first 74 lines come from `Constants.OutputFileHeader`.
4. Rebuild normally.

`Constants.OutputFileFooter` (the generated-code section, the controller and model `CA1515` overrides, and the test `CS1591` override) is appended to the output. It must stay last in the file.

## Conventions

- Rule-ID lists live only in `Constants.cs`. Do not duplicate them in the README or elsewhere.
- Adding an analyzer or changing a version means editing the `PackageReference` entries in the csproj; the generator discovers packages from there. `Microsoft.Bcl.AsyncInterfaces` is a deliberate runtime reference so analyzer assemblies load. Do not remove it.
- Analyzer types that cannot be built or whose `SupportedDiagnostics` throws (for example `SonarAnalyzer.ShimLayer` wrappers) are skipped on purpose.
- The compiler comes from the SDK. An analyzer package newer than the SDK's compiler fails the build with `CS9057`, so keep `Microsoft.CodeAnalysis.CSharp.CodeStyle` at or below the compiler version of the SDK in use (and of the SDK the workflow installs). Do not reference `Microsoft.Net.Compilers.Toolset` to work around it: the generator scans every `PackageReference` and throws `BadImageFormatException` on its native DLLs.
- Line endings: the repo is CRLF on Windows. Do not rewrite whole files to change endings.
- `EditorConfigGenerator.xml` (XML doc output) is tracked and changes on every Debug build. Do not commit it unless the diff is intentional.

## Releases

Every push to `main` that touches more than `*.md` or `.gitignore` creates a tagged GitHub release (patch bump by default; `#minor` or `#major` in the head commit message bumps the others). To push without releasing, put `[skip ci]` in the commit message. Pin changes to the workflow (runner image, action versions) are still pushes to `main`, so treat them the same way.

## Overrides of the global or profile rules

- Comments: this project is XML-doc-heavy by analyzer requirement. Follow the surrounding `///` style on members; still add no explanatory `//` comments.
- Style: the surrounding file wins. Keep the existing `Helpers`/`Parser` shapes rather than introducing records, primary constructors or `Result<,>`; this is a small console tool.
- Source control is unchanged: no new branches, no commits or pushes unless asked, commits authored only by the user.
