# Roblox Offsets Guides (Educational)

> [!WARNING]
> **Work in progress — not a current or stable release.**
>
> These guides are community research notes, not a verified offset reference. Roblox client updates can move code, and a guide that worked on one build may fail on another.

## Project status

| Item | Status |
| --- | --- |
| Release status | **WIP** — no tagged release yet |
| Last verified build | `version-52ce6b53b208434f` (project-level; README update 2026-12-26) |
| Current Roblox Windows LIVE build | `0.751.0.7511608` / `version-dad5a61e875c45b3` (checked 2026-12-30) |
| Verified against the current build? | **No** — treat every offset as unverified on current LIVE |
| Per-guide build metadata | Not recorded yet; see [GUIDE_TEMPLATE.md](GUIDE_TEMPLATE.md) |

Roblox updates the Windows client regularly, so the current build will change. The build above was checked on 2026-12-30 via the [WindowsPlayer LIVE endpoint](https://clientsettingscdn.roblox.com/v2/client-version/WindowsPlayer/channel/LIVE); check it yourself before relying on a guide. Individual guide pages do not yet record the build or binary hash they were verified against.

> [!TIP]
> **If you found this interesting, a star would be appreciated.**

**Co-authored with [WorldNikky](https://github.com/WorldNikky)**

Repository with various Roblox offset guides, explaining how to find them and what they're used for internally. The offset names used here are community-driven, so a name may not match the function's official name.

If you are new to IDA, read [Explanation.md](Explanation.md) for keybinds and terminology. Android guides are WIP in a separate repository: [Roblox Android Offset Guides](https://github.com/papernikky/Roblox-Android-Offset-Guides).

## Guide index

The guides below are in the main tree. Each one explains a locating method; inclusion here does **not** mean the offset is current. Unfinished or uncertain notes are kept in [`drafts/`](drafts/README.md).

### Engine

| Guide | What it covers |
| --- | --- |
| [capability](engine/capability.md) | Locating `Capability` and the capability/security struct fields. |
| [coroutine](engine/coroutine.md) | Coroutine helpers found through the `isyieldable` string and `.rdata` references. |
| [DataModel](engine/DataModel.md) | `FakeDatamodelPointer` and `RealDataModel` offsets with anchor strings. |
| [Fire, Invoke](engine/Fire,%20Invoke.md) | Remote methods: `FireServer`, `FireClient`, `FireAllClients`, `InvokeServer`, `InvokeClient`. |
| [GetGlobalState](engine/GetGlobalState.md) | `GetGlobalState` lookup with a two-string anchor and verification snippet. |
| [hashlookup](engine/hashlookup.md) | `HashLookUp` lookup via `data_model_service_init_part3_begin`. |
| [instance](engine/instance.md) | `instance.new`, instance methods (`FindFirstChild`, `GetChildren`, attributes), and `PushInstance`. |
| [luavmload](engine/luavmload.md) | `LuaVMLoad` via the `bytecode corrupted` string. |
| [mouse](engine/mouse.md) | `FireMouseClick`, `FireRightMouseClick`, and `FireProximityPrompt`. |
| [property](engine/property.md) | `GetProperty` and `GetPropertyData`. |
| [raknet](engine/raknet.md) | RakNet receive/send, error handling, vtable, and related networking functions. |
| [raycast](engine/raycast.md) | `ShapeCast`, `SphereCast`, `BlockCast`, `WorldRoot_Raycast`, and the fast-cluster entity vtable. |
| [RBXtransport](engine/RBXtransport.md) | RbxTransport client/app vtables, send/receive, channel config, streams, and RTTI. |
| [ScriptContextResume](engine/ScriptContextResume.md) | `ScriptContextResume` anchor string. |
| [Signals](engine/Signals.md) | `DisconnectConnect` and `FireTouchInterest`, plus `BasePart` and `Primitive` field offsets. |
| [sky](engine/sky.md) | `CubeTextures`, `DrawSkyEnv`, `SkyGroup`, and `SkyThread`. |
| [task](engine/task.md) | Task internals: `defer`, `spawn`, `delay`, `wait`, `desynchronize`, `cancel`, `synchronize`. |
| [TaskScheduler](engine/TaskScheduler.md) | `TaskSchedulerPTR` and `TaskSchedulerTargetFPS`. |
| [VisualEngine](engine/VisualEngine.md) | `VisualEnginePointer`. |

### Lua

| Guide | What it covers |
| --- | --- |
| [lua_error](lua/lua_error.md) | `lua_error` anchor via the `stack overflow` string. |
| [lua_newstate](lua/lua_newstate.md) | `lua_newstate` via the `Failed to create Lua state` string. |
| [lua_pushfstring](lua/lua_pushfstring.md) | `lua_pushfstring` via several anchor strings. |

### luaL

| Guide | What it covers |
| --- | --- |
| [luaL_argerror](luaL/luaL_argerror.md) | `luaL_argerror` via the invalid-argument message. |
| [luaL_error](luaL/luaL_error.md) | `luaL_error` via the protected-metatable string. |
| [luaL_getmetafield](luaL/luaL_getmetafield.md) | `luaL_getmetafield` via the protected-metatable string. |

### Luau

| Guide | What it covers |
| --- | --- |
| [dumpgco](luau/dumpgco.md) | `dumpgco` and the GC dump strings. |
| [ktable](luau/ktable.md) | `KTable` lookup via a type-error string. |
| [loadsafe](luau/loadsafe.md) | `loadsafe` and the `bytecode corrupted` anchor. |
| [lua_checkstack, pseudo2addr, luaO_Nilobject, luaH_dummynode](luau/lua_checkstack,%20pseudo2addr,%20luaO_Nilobject,%20luaH_dummynode.md) | Four small Luau internals grouped into one guide. |
| [luaA_toobject](luau/luaA_toobject.md) | `luaA_toobject` and argument conversion. |
| [luaB](luau/luaB.md) | Base-library functions such as `assert` and `setmetatable` (multiple offsets in one guide). |
| [luaC_dump](luau/luaC_dump.md) | `luaC_dump` via the GC dump string. |
| [luaC_init](luau/luaC_init.md) | `luaC_init` via the `InvalidInstance` string. |
| [luaC_Step](luau/luaC_Step.md) | `LuaC_Step`. |
| [LuaD_Throw](luau/LuaD_Throw.md) | `LuaD_Throw` via the `stack overflow` string. |
| [luaF_FreeProto](luau/luaF_FreeProto.md) | `luaF_FreeProto`. |
| [luag_runerror](luau/luag_runerror.md) | `luaG_runerror` via the `table overflow` string. |
| [luaH_clone](luau/luaH_clone.md) | `luaH_clone` via the protected-metatable string. |
| [luaM_visitgco](luau/luaM_visitgco.md) | `luaM_visitgco` via the GC dump string. |
| [luaO_pushfstring](luau/luaO_pushfstring.md) | `luaO_pushfstring` via the `stack overflow` string. |
| [luau_execute](luau/luau_execute.md) | `luau_execute` via the `iterate over` string. |
| [newpage](luau/newpage.md) | `newpage` via the `ipairs` string. |
| [OpcodeLookUpTable](luau/OpcodeLookUpTable.md) | Opcode lookup table via the `bytecode corrupted` string. |
| [print](luau/print.md) | `print` internals (long pseudocode reference). |
| [tclone](luau/tclone.md) | `tclone` via the protected-metatable string. |

### Misc

| Guide | What it covers |
| --- | --- |
| [castargs](misc/castargs.md) | `CastArgs` via the missing/nil argument message. |
| [enableloadmodule](misc/enableloadmodule.md) | `EnableLoadModule`. |
| [FFlag](misc/FFlag.md) | `GetFFlag`, `SetFFlag`, `FFlagPointer`, `BooleanType`, and arbitrary FFlag access. |
| [flogdatabank](misc/flogdatabank.md) | FLog databank lookup. |
| [Identity](misc/Identity.md) | `IdentityPTR`. |
| [printidentity](misc/printidentity.md) | `PrintIdentity`. |

## Drafts and unfinished notes

The following pages are unfinished, uncertain, or contain unresolved placeholders. They live under [`drafts/`](drafts/README.md) and are **not** part of the main guide index:

- [YARA notes](drafts/engine/yara.md) — explicitly unfinished; no verified offsets recorded.
- [Bytecode signing notes](drafts/engine/bytecode.md) — author is unsure what the material is for; anchors only, no final offsets.
- [getLuauSecurityFlags](drafts/engine/getLuauSecurityFlags.md) — unresolved float-pattern placeholder; usefulness unconfirmed.
- [require bypass](drafts/engine/require%20bypass.md) — unresolved `____` and `___` placeholders in the pseudocode.

## Adding or updating a guide

1. Copy [GUIDE_TEMPLATE.md](GUIDE_TEMPLATE.md) and replace every placeholder.
2. Record the exact Roblox build, binary SHA-256, RVA/anchor, and verification steps used.
3. Only add a page to the main guide index when it is complete enough to reproduce. Otherwise, put it in `drafts/`.
4. If you could not verify the page against the current build, say so explicitly in the page.
5. Name the build and the date checked; do not claim a guide is current without re-checking it.

# DISCLAIMER

> [!CAUTION]
> What is provided in this repository is purely for **educational purposes**, the author **does not support any types of client modification**.
>
> **The author takes no liability or responsibility** for how information provided in this repository is used. As stated before, the author is completely against client modifications.
>
> **Using this with malicious intent directly violates Roblox™ Terms of Service (ToS), which may result in account termination.** Any information about use of this data with malicious intent will be reported by the author.

Roblox™ employees and engineers are directly allowed to use this repository to patch whatever they need. Furthermore, **if requested the repository will be taken down as soon as the author sees the notice. The author will fully cooperate under any circumstances.**

> [!IMPORTANT]
> For any issues or information you can directly contact me using information below:
>
> **DISCORD:** `papernikky`
>
> **EMAIL:** [nikky@nikky.me](mailto:nikky@nikky.me)
>
> **I PROVIDE HELP ONLY WITH MY GUIDES, PLEASE DON'T DM ME FOR UNRELATED STUFF**
>
> **Do not be scared to contact me if you have questions or issues, I'm always happy to help!**

_This repository is licensed under the terms of the **PaperNikky Public License (PNPL-NC-1.0)**._ See [LICENSE.txt](LICENSE.txt).

This means that you are legally **not allowed** to sell, paywall or monetize content in this repository. The author reserves full right to issue legal take-down notices for any violations.

Proper credit must be present to the author(s) of this repository if any original work is present.
