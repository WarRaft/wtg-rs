# wtg-rs

Reader, writer and text form of `war3map.wtg`, the trigger editor's GUI
triggers, categories and variables; `.trg` files (a trigger of its own);
their JASS; and the trigger editor's view (`ui`). The [wc3-rs](../wc3-rs)
editor opens the file as text and builds maps from `.trg` files.

## At a glance

- **Code:** `src/lib.rs` (classic layout, `TriggerData::parse`,
  `parse_any`), `src/tree.rs` (1.31 layout: `Tree`, `parse_tree`, `split`,
  `join`, `TreeExtra`), `src/text.rs` (whole-file text, `.trg`,
  `to_files`/`from_files`, `semantic_tokens`, `read_call`, `read_param`,
  `param_text`, `call_text`, `Scope`, `file_name`, `VARIABLES_FILE`),
  `src/jass.rs` (`compile`, `map_variable`, `ident`), `src/ui.rs` (`Ui`:
  `parse`, `render`, `presets_of`, `calls_returning`, `takes_value`,
  `new_call`, `blocks`), `src/main.rs` (CLI).
- **Build / test:** `cargo test`; `WTG_DATA=<TriggerData.txt>
  WTG_CORPUS=<folder of map folders> cargo test --release corpus --
  --ignored`. Exact (binary and text) on 207 files, 15 787 triggers,
  218 486 ECAs.
- **CLI:** `wtg-rs TriggerData.txt war3map.wtg` (check); `--text`;
  `--from-text TriggerData.txt map.ini war3map.wtg`.

## Rules

- **Reading needs the editor's `UI\TriggerData.txt`** (parameter counts
  aren't in the file), as World Editor does; writing doesn't, nor does
  reading the text (given one, every name and count is checked). A modded
  editor's map (UMSWE, YDWE, JAPI's) needs its file (one map uses
  `CreateTimer`, only UMSWE's has it).
- **Without it, the file's own counts** (`TriggerData::of_file`): how many
  parameters each function takes is worked out so that the whole file
  reads to its end, for a list of triggers or one taken away; no names or
  types come of it. Checked on real maps against the editor's data
  (`counts_of_real_files`, `WTG_FILES`, `WTG_DATA`): the same; 1.1 MB took
  9 s, a map's usual file no time.
- **Kept as read:** a function parameter's leftover value (`DoNothing`
  under `ReturnAction`, `""` under a condition); kind `-1` with `""` (85);
  a TFT trigger's "is a comment" of any number (other tools write up to
  32 754).
- **1.31's tree works with everything made for the classic layout:**
  `tree::split` gives `Triggers` + `TreeExtra` (ids, parents, order,
  header numbers), `tree::join` the same bytes when unchanged. In
  `Triggers` a category's `index` is its id and a trigger's `category` its
  parent's id (map's: 0); `TreeExtra` runs parallel (`None`: new). New
  things get their type's next id, go where they are in the text (else at
  the end); header counts change by what was added or deleted. Nested
  categories show flat (each its `parent=`). No map at hand is 1.31
  (Reforged keeps maps in CASC): checked against HiveWE and by tests.
- **A `.trg` is a source of its own**, not a form of `war3map.wtg`: its
  format may grow past what wtg holds; `from_files` says what can't go
  back (a private or local variable, a trigger outside a category's
  folder, nested folders …), each with its file.
- **Trigger names in JASS are World Editor's** (`jass::ident`), a function
  of the name alone: each UTF-8 byte not an ASCII letter, digit or `_` is
  `_` (a Cyrillic letter is two), a trailing `_` gets a `u`
  (`DOOR CLOSE 3 1 Копировать` → `DOOR_CLOSE_3_1` + 21 `_` + `u`). Matches
  maps' `war3map.j` (three maps, all 1057 triggers), so references stay
  true and nothing about it is kept in the text.

## Reference: binary

Little-endian; strings NUL-ended UTF-8; `(7)` = TFT only.

| type | field |
|---|---|
| char[4] | `WTG!` |
| u32 | version: 4 RoC, 7 TFT (`0x80000004` from 1.31) |
| u32 + categories | index (i32), name, (7) is a comment (u32) |
| u32 | 1 RoC, 2 TFT |
| u32 + variables | name, type (`unit`, `integer` ...), unknown (u32: 1; WE drops a variable with 0), is array (u32), (7) array size (u32), has initial value (u32), initial value |
| u32 + triggers | name, description, (7) is a comment (u32), enabled, custom text (code in `war3map.wct`), initially off, run on map init (u32 each), category index (i32), u32 + ECAs |

- **ECA:** kind (u32: 0 event, 1 condition, 2 action), (nested) its block
  (u32), name, enabled (u32), parameters (count from TriggerData), (7)
  u32 + nested ECAs (if/then/else: condition 0, then 1, else 2; a loop's
  actions 0).
- **Parameter:** kind (u32: 0 preset, 1 variable, 2 function, 3 string —
  numbers are strings), value, has call (u32), then the call: kind (0–2 as
  an ECA's, 3 a function returning a value), name, has parameters (u32,
  always 1), its parameters; (7, after a call) u32 0; is array (u32), then
  the index parameter.
- **1.31:** `0x80000004`, version, four u32 (1, 0, 0, 0); for categories,
  triggers, comments, scripts, variables each a count and the deleted
  indexes; two u32; the game (1 or 2); variables (as above, each followed
  by its id and parent's); element count (one more than follow); two u32;
  the map's file name; two u32; (7) one more u32; then elements: u32 type
  — 4 category (id, name, (7) is a comment, has children, parent); 8, 16,
  32 trigger, comment, script (a trigger as above, id after the comment
  flag, parent in place of category); 64 variable (id, name, parent). An
  id's high byte is its type (category 0x02, trigger 0x03, comment 0x04,
  variable 0x0C …).

## Reference: text

BNI: `[wtg]` (versions), then a section per category, variable, trigger.
A value is the rest of its line as is (BNI quotes and commas mean nothing:
`bni_rs::parse_with`); `semantic_tokens` highlights functions, variables,
strings, presets, numbers.

```ini
[wtg]
version=7
game=2

[category]
index=1
name="Hints"

[variable]
name="DraeneiUsed"
type="boolean"
size=1
initial="false"

[trigger]
name="Hint Draenei"
category=1
event=MapInitializationEvent()
action=IfThenElseMultiple()
>condition:0=OperatorCompareBoolean($DraeneiUsed, OperatorEqualENE, "false")
>action:1=TriggerSleepAction("30.00")
>!action:2=DoNothing()
```

- Key: `event`, `condition`, `action`, after `!` when disabled; nested: a
  `>` per level and `:` + its block.
- Parameters: `Name(...)` a call (`event:`/`condition:`/`action:` before
  it for those), `$name` variable, `"text"` string (JASS escapes `\"`,
  `\\`, `\n`, `\r`, `\t`; names and descriptions too), bare word preset,
  `[index]` array index, `~"value"` the value under a call when it isn't
  the call's name, `#n"value"` a parameter of kind `n`.
- Flags only when not default (`enabled=1`; `comment`, `custom_text`,
  `initially_off`, `run_on_init` 0); a variable's `unknown` only when not 1.
- **1.31** (`to_text_any`, `to_text_tree`): `[wtg]` adds `tree=1`, `map=`,
  `map_element=` and, if not all zero, `tree_a=`, `counts=`,
  `deleted_<kind>=`, `tree_b=`, `elements_past=`; sections in tree order
  (variables among categories and triggers); a category has `open=`,
  `parent=`; a variable `id=`, `parent=`; a trigger `id=` (and `element=`
  when its type isn't what its flags say). No `id=`: new. `from_text` →
  `Parsed::tree`; `Parsed::to_file` gives either layout.

## Reference: .trg files

- `trigger_from_text` / `trigger_to_text`: one trigger, a `[trigger]`
  section without `category` (its folder is its category), always version
  7. Reading keeps what it can (a line with an error is left out, with
  what's inside it) and each ECA's line in tree-walk order, for an editor
  to map back.
- It may declare `[variable]`s with `scope=` (`text::Scope`): none a map
  global, `private` a global of the file, `local` a local of its trigger's
  actions (seen in all of them, nested blocks included).
- `to_files`: a folder per category, a `.trg` per trigger, variables in
  `_variables.trg`. The game builds top to bottom, so order is in names:
  folder `000_Init` (number and name), file `000_Spawn.trg` (number in its
  category; more digits past a thousand); the trigger's own name stays in
  its text. Names safe on every system (`file_name`). Categories are the
  folders (empty ones given apart), named without their number, numbered
  from 0 in order (WE's own numbers aren't in the files).

## Reference: JASS

`jass::compile` gives a trigger file's JASS in this toolchain's JASS
(which the build lowers to the game's; jass-rs README): no `set`, `call`,
`local`, no `takes nothing returns nothing`, globals at top level, the
trigger made where declared (`trigger gg_trg_<name> = CreateTrigger()`)
and set up in its own `main` the build merges (WE's `InitTrig_<name>`).

- Functions named as WE's (`Trig_<name>_Conditions`,
  `Trig_<name>_Actions`); variables `udg_<name>`, private
  `udg_<trigger>__<name>`, locals by name; presets as their code;
  functions by `_Name_ScriptName`; values by type (`"text"`, `'hfoo'`,
  `10`).
- The actions are one function: `ForGroupMultiple`, `ForForceMultiple`,
  `Enum...Multiple` are loops in it (a copy of the group emptied with
  `FirstOfGroup`; player slots; what's gathered first), their responses
  (`GetEnumUnit` …) the loop's.
- A condition where a `boolexpr` goes (`...Matching`): its own function,
  `Condition(function Trig_<name>_Filter<n>)`. An action where `code`
  goes: its own function made as the actions (`Trig_<name>_Action<n>`,
  own loop locals). WE's `Trig_<name>_Func...`.
- Disabled things aren't there; a comment (`comment=1`) is no trigger; a
  disabled trigger's `gg_trg_` is declared, its functions left out;
  custom text (`custom_text=1`) is its code in `war3map.wct`: `gg_trg_`
  declared and its `InitTrig_<name>` called (WE's `InitCustomTriggers`).
- `map_variable`: as `InitGlobals` sets it — its value, else its type's
  default (`[TriggerTypeDefaults]`), else `""` for a string. A trigger
  variable gets `CreateTrigger()` only if the editor's data says so
  (`trigger=CreateTrigger()`, a `TriggerData.patch.txt`): the game's WE
  makes none (Diablo III beta), CruiserCommand's does.

## Reference: the editor's view (`ui`)

- `Ui::parse`: `UI\TriggerData.txt` (categories with names and icons,
  types, presets, parameter types and category of each function) and
  `UI\TriggerStrings.txt` (title, phrase, hint); `WESTRING_` keys resolved
  by the caller from `UI\WorldEditStrings.txt`.
- `Ui::render`: a trigger as the editor shows it — phrases after their
  category's name unless hidden (`Unit - Create 1 hfoo for Player 1 (Red)
  at (Center of (Playable map area)) facing Default building facing
  degrees`), calls in parentheses, presets by name, nested lines in
  blocks. A phrase's `~Name`s are the parameters in order.
- The view borrows: `View<'a>` from the `Ui` and the `Trigger` it's made
  of (names, hints, icons, phrase texts, presets and values not copied;
  `Span::Text` and paths are `Cow`): a view is made for every query of
  the trigger editor. Function lookups make no key (`functions` by kind,
  then name). The Castle's 752 triggers: 15.6 ms to 7.1 ms all.
- Each shown parameter has a path (`2.0.i`: the third parameter's call's
  first parameter's array index) for editing; `presets_of`,
  `calls_returning`, `takes_value` (types based on `integer`, `real`,
  `string`), `new_call` (defaults from `_Name_Defaults`).
- `ui::blocks`: which functions have blocks (not in the files):
  if/then/else's three, `AndMultiple`'s and `OrMultiple`'s conditions, a
  loop's actions for every other `...Multiple` action.
