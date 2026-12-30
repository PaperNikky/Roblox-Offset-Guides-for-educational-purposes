# Drafts

> [!WARNING]
> These pages are unfinished, uncertain, or contain unresolved placeholders. They have not been verified against the current Roblox build. They are kept for reference and are intentionally excluded from the main guide index.

| Draft | Why it is here |
| --- | --- |
| [YARA notes](engine/yara.md) | Author states the page is unfinished; it has no verified offset table. |
| [Bytecode signing notes](engine/bytecode.md) | Author is unsure what the material is for; it records anchors without final verified offsets. |
| [getLuauSecurityFlags](engine/getLuauSecurityFlags.md) | Original note contains an unresolved float-pattern placeholder, and the author is unsure whether the offset is useful. |
| [require bypass](engine/require%20bypass.md) | Pseudocode still contains unresolved `____` and `___` placeholders. |

## Moving a draft back to the main guides

1. Fill in every missing value and remove the placeholders.
2. Verify the offset against a recorded Roblox build and binary hash.
3. Add the metadata described in [GUIDE_TEMPLATE.md](../GUIDE_TEMPLATE.md).
4. Move the page out of `drafts/` into the appropriate directory (`engine/`, `lua/`, `luaL/`, `luau/`, or `misc/`).
5. Add it to the index in the [README](../README.md) only after it is complete enough to reproduce.
