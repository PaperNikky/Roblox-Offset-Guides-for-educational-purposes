# {{Offset or function name}}

<!--
Copy this template when adding a guide. Save the copy under the appropriate directory
(engine/, lua/, luaL/, luau/, or misc/), replace every {{...}} placeholder, and delete
this comment. Do not add the page to the main README index until it has been verified
against the recorded build.
-->

## Metadata

| Field | Value |
| --- | --- |
| Status | `Draft` / `Partial` / `Verified` |
| Category | `Engine` / `Lua` / `luaL` / `Luau` / `Misc` |
| Roblox build | `version-{{batch}}` (client `{{0.xxx.x.xxxxxxx}}`) |
| Binary SHA-256 | `{{SHA-256 of RobloxPlayerBeta.exe}}` |
| Last verified | `{{YYYY-MM-DD}}` |
| Verified by | `{{name}}` |
| Author / credits | `{{name or source}}` |
| Difficulty | `Beginner` / `Intermediate` / `Advanced` |

## What it is

{{One or two sentences describing the function or offset and what it is used for.}}

## Prerequisites

- IDA Pro {{version}} (or another disassembler, named explicitly)
- `RobloxPlayerBeta.exe` matching the build and hash above
- {{Any other tools, symbols, or reference binaries}}

## How to locate it

1. {{Open the binary and go to the stated module/section.}}
2. {{Search for this exact string, byte pattern, or RTTI name: `...`}}
3. {{Follow the xref, decompile, or inspect the surrounding code.}}
4. {{Describe the distinguishing code shape that confirms the match.}}

## Signature and anchor

- RVA: `{{0x...}}`
- Image base: `{{...}}`
- Anchor string or bytes: `{{exact value}}`
- Expected call signature or decompiled shape: `{{...}}`
- Related offsets: `{{...}}`

## Verification

- [ ] The anchor is present exactly once, or the chosen xref is explained.
- [ ] The decompiled function matches the expected signature/shape.
- [ ] The offset resolves correctly on the recorded build and binary hash.
- [ ] The page was re-checked after the most recent client update, or is clearly marked as unverified.
- [ ] Any values that could not be confirmed are marked `PLACEHOLDER` rather than left blank.

## Changes across builds

| Build | Date checked | Change |
| --- | --- | --- |
| `{{version-...}}` | `{{YYYY-MM-DD}}` | `{{Initial guide / moved offset / new anchor / unchanged}}` |

## References

- {{Links to related guides, upstream source, or discussion.}}
