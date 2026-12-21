# AGENTS.md

## What this is
A WinForms take on the same game as `engziada/GeeksGameFinal`: drag country-flag faces into the matching country boxes. It is a solution wrapper around one project, `GeeksGame1`, and it was superseded by `GeeksGameFinal` (WPF, more complete). The repo name is misspelled ("Dekstop"). Untouched since 2020-10-29.

## Stack
C# on .NET Framework 4.8, WinForms, non-SDK-style project (`ToolsVersion="15.0"`). Face images per country under `GeeksGame1/Images/{Chineese,Japanese,Korean,Thai}/`.

## Entry points
`GeeksGame1.sln` → `GeeksGame1/GeeksGame1.csproj` → `Form1.cs` and `Form1.Designer.cs` (the form class is `frm_Main`; drag handling is in `Form1.cs`).

## Run
Open `GeeksGame1.sln` in Visual Studio 2022 with the ".NET desktop development" workload and run. No command-line build was verified.

## Test
None.

## Deploy
None.

## Conventions
- Do not extend this copy. If the game is revived, work in `engziada/GeeksGameFinal` and keep this one as history.
- `Chineese` is a misspelled folder name in the assets; do not rename it without fixing the code references.

## Current state
Two commits, both 2020-10-29: "Add project files." and the `.gitignore`. Nothing since. It predates the WPF final and was abandoned in its favour.

## Pointers
`GeeksGame1/Form1.cs`, `GeeksGame1.sln`.
