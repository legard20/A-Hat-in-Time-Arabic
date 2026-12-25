# Bubble Width Root-Cause Audit & Fix (`bubble_width_fix.md`)

**Scope & safety:** Workspace-only copy (`D:\HatinTime_Arabic_Workspace\extracted\patched_upks\HatinTimeGameContent.u`). The real game install (`D:\Games\A-Hat-in-Time-SteamRIP.com\HatinTime\HatinTimeGame\CookedPC\HatinTimeGameContent.u`) was **never modified** (verified SHA-256 unchanged: `E88EB3E3D5327D8E1ABC571C383B151128C2DA78887E5DD4AE9DE3FDCE25FB15`). Original backup preserved at `D:\HatinTime_Arabic_Workspace\backup\pre_bubble_width_fix\HatinTimeGameContent.u`.

---

## Summary Table

| constant | old value | new value | file | line / offset | keys affected | verified |
|---|---:|---:|---|---|---|---:|
| `Default__Hat_BubbleTalker_NPC.m_fFontScale` | `1.5` (`00 00 C0 3F`) | `1.0` (`00 00 80 3F`) | `HatinTimeGameContent.u` (workspace copy: `extracted\patched_upks\HatinTimeGameContent.u`; uncompressed, `comp_flags=0`) | Export `Default__Hat_BubbleTalker_NPC` (`0x6A6733`), property offset **`0x6A67BC`** (single byte changed: `0x6A67BE: C0 → 80`) | `242` entries in `sequences/metro_cats.int` (+ any runtime `Hat_BubbleTalker_NPC` smalltalk) | **Yes** (`0` lines > `24ch`, `0` lines > `85%` / `850u`, `0` lines > `100%` / `1000u`, real game untouched) |
| `Default__Hat_BubbleTalker_NPC.MaxWidth` | `40.0` (`00 00 20 42`) | `40.0` *(unchanged)* | `HatinTimeGameContent.u` | Export `Default__Hat_BubbleTalker_NPC`, offset `0x6A6800` | *(same; effective `GetTextMaxWidth()` rises from `26.67` → `40.0` via `m_fFontScale`)* | **Yes** |
| `Default__Hat_BubbleTalker.MaxWidth` / `m_fFontScale` | `80.0` / `1.0` | `80.0` / `1.0` *(unchanged)* | `HatinTimeGameContent.u` | Export `Default__Hat_BubbleTalker` (`0x6A1691`), `MaxWidth` at `0x6A1745` | `2,101` entries across `55` large-dialogue files (`0` lines > `62ch`) | **Yes** |
| `Default__Hat_BubbleTalker_Partner.MaxWidth` / `m_fFontScale` | `27.0` / `1.8` | `27.0` / `1.8` *(unchanged)* | `HatinTimeGameContent.u` | Export `Default__Hat_BubbleTalker_Partner` (`0x6AB0AA`), `MaxWidth` at `0x6AB0E2`, `m_fFontScale` at `0x6AB0C6` | Co-op partner bubble only (explicit own defaults) | **Yes** |
| `Hat_BubbleTalker_Compiler.Parse` `CharactersFromEnd` | `(MaxWidth > 15) ? 15 : 3` | *(unchanged)* | `HatinTimeGameContent.u` | Bytecode `0x03B8`–`0x03D2` | Shared soft-wrap margin across all bubbles (`15` for both `80.0` and `40.0`) | **Yes** |
| `FILE_LINE_LIMITS["sequences/metro_cats.int"]` (`max_chars` / `hard_max_chars`) | `12` / `12` | `12` / `12` *(held until runtime installer ships the `m_fFontScale` patch together with re-wrapped text)* | `scripts/arabic_text_utils.py` | Lines `29–35` | `242` entries in `sequences/metro_cats.int` | **Yes** (must NOT be raised without the UPK patch, or unpatched game wraps at `11.67`) |

---

## Question 1 — One Shared Constant or Two?

**Two separate class defaults, plus one shared soft-wrap offset.** *(Note: the game ships cooked `.u` packages with no `.uc` source files; all facts below were read directly from `HatinTimeGameContent.u` bytecode and default property tables.)*

1. **Large dialogue bubble (`Hat_HUDElementBubble` → spawns `Hat_BubbleTalker_Player`, inherits `Hat_BubbleTalker`):**
   - `Hat_HUDElementBubble.SpawnBubbleTalker` (`HatinTimeGameContent.u`, bytecode `0x001A`) spawns `Hat_BubbleTalker_Player`.
   - `Default__Hat_BubbleTalker` (`0x6A1691`): `MaxWidth = 80.0` (`0x6A1745`), `m_fFontScale = 1.0`, `m_fScale = 0.9` (`0x6A16E5`).
   - `Hat_BubbleTalker.GetTextMaxWidth()` (`0x0000`): `return (self.MaxWidth / self.m_fFontScale);` → **`80.0`**.
2. **NPC / ambient bubble (`Hat_BubbleTalker_NPC`):**
   - `Default__Hat_BubbleTalker_NPC` (`0x6A6733`): `MaxWidth = 40.0` (`0x6A6800`), `m_fFontScale = 1.5` (`0x6A67BC`), `m_fScale = 0.4` (`0x6A67A0`).
   - `Hat_BubbleTalker_NPC.GetTextMaxWidth()` (`0x0000`): `return (super.GetTextMaxWidth() * ((ConversationType != None) ? ConversationType.default.SmallContainer_AllowedTextWidthScale : 1.0f));`
     - `Regular` / `Gloom` / `Scream` / `Uncanny` (`scale = 1.0`): `40.0 / 1.5 =` **`26.6667`**
     - `Gossip` / `Internet` (`scale = 1.2`): `26.6667 * 1.2 =` **`32.0`**
3. **One shared soft-wrap offset in `Hat_BubbleTalker_Compiler.Parse` (`0x03B8`–`0x03D2`):**
   ```unrealscript
   CharactersFromEnd = (MaxWidth > 15) ? 15 : 3;
   // Soft wrap fires at a space when LineLength >= (MaxWidth - CharactersFromEnd)
   ```
   - Large bubble: `80.0 - 15 =` **`65.0`**
   - NPC bubble (`Regular` etc.): `26.6667 - 15 =` **`11.6667` (`~11.7`!)**
   - NPC bubble (`Gossip` / `Internet`): `32.0 - 15 =` **`17.0`**
   - Partner bubble (`27.0 / 1.8 = 15.0`): `15.0 - 3 =` **`12.0`**
4. **Workspace build-script mirror:**
   - `scripts/arabic_text_utils.py` keeps them separate: `DEFAULT_DIALOGUE_PROFILE` (`max_chars=62`, lines `16–22`) vs `FILE_LINE_LIMITS["sequences/metro_cats.int"]` (`max_chars=12`, lines `29–35`).

---

## Question 2 — Real Capacity from Actual Game Font Metrics

Metrics from `extracted/font_widths_CurseCasualBig.json` (`CurseCasualBig` = `54 px` Tajawal Bold packed at `sx=0.90`):
- All `192` Arabic glyphs: `min = 4.0 u`, `avg = 32.87 u`, `max = 71.0 u`
- Latin `a–z`: `min = 8.0 u`, `avg = 23.69 u`, `max = 41.0 u`; Space `U+0020`: `12.0 u`
- **Weighted real Arabic char in `metro_cats.int`:** **`25.69 u`** incl. spaces (`27.86 u` excl. spaces; `1.18×` wider than Latin `a–z`).

Because both `VSize.X` and `FontSize` scale linearly with `ClipX`, character capacity is **resolution-independent**:
- `Hat_BubbleTalker` (Large): `VSize.X = 0.756 * ClipX` (`1451.5 px` @ 1080p), `FontSize = 0.000324 * ClipX` → **`2,333.3 u`** total (`70%` = `1,633.3 u` = **`63.6` Arabic chars**; `78%` = `1,820.0 u` = **`70.8` chars**; `85%` = `1,983.3 u` = **`77.2` chars**).
- `Hat_BubbleTalker_NPC` (`Regular`, **OLD `m_fFontScale=1.5`**): `VSize.X = 0.144 * ClipX` (`276.5 px` @ 1080p), `FontSize = 0.000216 * ClipX` → **`666.7 u`** total:
  - `100%` edge-to-edge (`666.7 u`): **`25.9` avg Arabic chars** (`28.1` Latin)
  - `85%` inside border (`566.7 u`): **`22.1` avg Arabic chars** (`23.9` Latin)
  - `78%` safe padding (`520.0 u`): **`20.2` avg Arabic chars** (`21.9` Latin)
  - `70%` (`466.7 u`): **`18.2` avg Arabic chars** (`19.7` Latin)
- **Why only raising `MaxWidth` (`40.0 → 58.5`) fails visually:** At `24` chars with `m_fFontScale=1.5`, **`41` lines in `metro_cats.int` exceed `666.7 u` (`100%` edge-to-edge)** — up to **`750.0 u` (`112.5%` of the bubble!)** — and **`194` lines exceed `566.7 u` (`85%`)**.
- `Hat_BubbleTalker_NPC` (`Regular`, **NEW `m_fFontScale=1.0`**): `VSize.X` stays **`0.144 * ClipX` (`276.5 px` @ 1080p)** — bubble size and screen position do **not** change — while `FontSize` drops to `0.000144 * ClipX` → **`1,000.0 u`** total:
  - `100%` edge-to-edge (`1,000.0 u`): **`38.9` avg Arabic chars**
  - `85%` inside border (`850.0 u`): **`33.1` avg Arabic chars**
  - `78%` safe padding (`780.0 u`): **`30.4` avg Arabic chars**
  - Effective `GetTextMaxWidth()` rises automatically to `40.0 / 1.0 =` **`40.0`** → soft wrap rises to `40.0 - 15 =` **`25.0` chars** (`Gossip`/`Internet`: `48.0 - 15 = 33.0` chars).

---

## Question 3 — Source Fix & Ambient Single-Line Check

- **Fix applied in workspace copy only:** `Default__Hat_BubbleTalker_NPC.m_fFontScale`: **`1.5` → `1.0`** (`0x6A67BC`: `00 00 C0 3F` → `00 00 80 3F`, single byte diff `0x6A67BE: C0 → 80`).
- **Unique 68-byte signature for future runtime installer patching** (matches `1` time in original, `0` in patched; patched form matches `0` in original, `1` in patched — includes `m_fScale = 0.4` so it cannot collide with `PlayerRadio`):
  - `PRE (40 B): 00 00 00 00 04 00 00 00 00 00 00 00 CD CC CC 3E D5 4C 00 00 00 00 00 00 72 2A 00 00 00 00 00 00 04 00 00 00 00 00 00 00`
  - `ORIG (4 B): 00 00 C0 3F` → `NEW (4 B): 00 00 80 3F`
  - `POST (24 B): 2E 73 00 00 00 00 00 00 86 0B 00 00 00 00 00 00 08 00 00 00 00 00 00 00`
- **Ambient single-line check (`sequences/metro_cats.int`, `242` entries):**
  - Only **`58 / 242`** entries are `≤ 24` chars total (single line). The other **`184 / 242`** are multi-clause sentences (`25–92` chars) that cleanly wrap to `2–5` lines (down from `6–12` lines!) instead of overflowing. Keeping `arabic_text_utils.py` per-file limits separate (`metro_cats.int` = `24` once shipped with this UPK patch vs `62` for large dialogue) is mandatory.
- **Note on shipping:** Do **not** raise `FILE_LINE_LIMITS["sequences/metro_cats.int"]["max_chars"]` from `12` to `24` in `arabic_text_utils.py` unless the runtime installer also applies this `HatinTimeGameContent.u` signature patch — otherwise players without the UPK patch hit the engine's `11.67` soft wrap.

---

## Question 4 — Full Verification Over Every Bubble Key (`56` Files, `2,343` Entries)

| Surface | Files | Entries | Wrap Limit | Soft Wrap | Max Line (chars / width) | Lines > Limit | Lines > 85% / 78% | Lines > 100% | Entries > 4 Lines |
|---|---:|---:|---:|---:|---|---:|---:|---:|---:|
| **NPC / Ambient** (`sequences/metro_cats.int`, with `m_fFontScale=1.0`) | `1` | `242` | `24 ch` | `25.0 ch` | `23 ch` / **`786.0 u`** (`78.6%` of `1000 u`) — `[S2548] metrocat_3p_ignored_1` | **`0`** | `0` (>85%) / `1` (>78%: `S2548`) | **`0`** | `1` (`[S2653] gacha1`, `5` lines, down from `12`) |
| **Large Dialogue** (all other `55` bubble files) | `55` | `2,101` | `62 ch` | `65.0 ch` | `58 ch` / **`1555.0 u`** (`66.6%` of `2333.3 u`) — `Tag_Convos.int::Tutorial1` | **`0`** | **`0`** (>70% `1633.3 u` and >78% `1820 u`) | **`0`** | *(1 protected: `S2753`)* |

- **Keys exceeding the new `24ch` / `850u` (`85%`) NPC capacity:** **NONE (`0`).**
- **Single line slightly over `78%` (`780 u`):** `[S2548] metrocat_3p_ignored_1` (`23 ch`, `786.0 u` = `78.6%` of `1,000 u` — still well inside `850 u` and `1,000 u`).
- **Keys exceeding `4` lines in `metro_cats.int`:** `[S2653] gacha1` (`5` lines, down from `12` lines).
- **Large dialogue keys exceeding `62ch` / `1,633.3u` (`70%`):** **NONE (`0`).**

### File Hashes (Verification)
- Original `HatinTimeGameContent.u` (real game, **untouched**): `E88EB3E3D5327D8E1ABC571C383B151128C2DA78887E5DD4AE9DE3FDCE25FB15` (`13,401,880` bytes)
- Workspace backup `backup\pre_bubble_width_fix\HatinTimeGameContent.u`: `E88EB3E3D5327D8E1ABC571C383B151128C2DA78887E5DD4AE9DE3FDCE25FB15`
- Workspace patched `extracted\patched_upks\HatinTimeGameContent.u`: `CB633504C5A2E0DFE48D7C2F8DDD8FB1B6BD280D9C2EE9736B1DC6C80C233E2C` (`13,401,880` bytes)
