# XXMI changes

This fork of [lupomikti/tree-sitter-migoto](https://github.com/lupomikti/tree-sitter-migoto) tracks
the XXMI dialect of 3DMigoto `.ini` files for [xxmi-lang](https://github.com/xxmi-lang/xxmi-lang).
Upstream's copyright and MIT license are unchanged; our changes are MIT as well.

Rules for changes in this fork:

- One construct per commit, each with a `test/corpus/xxmi.txt` case.
- No reformatting of unrelated grammar code; node names stay compatible with upstream queries.
- Every change cites where the XXMI DLL defines the construct
  (`SpectrumQT/XXMI-Libs-Package`, checked at commit `34fa32f`).
- Upstream `main` is merged monthly (see `.github/workflows/upstream-sync.yml`).
  Resolve conflicts in favor of upstream's structure, then re-apply these fixes.

## Changes

Upstream 0.9.4 (merged here on 2026-10-19) fixed changes 1–4 in its own way: `0c1ac03` (1),
`b0e0ebb` (2), `a4ff97c` (3 and 4). Their tests below still pass on upstream's code. The one piece
re-applied on top is in change 3: upstream accepts a bare pool through the hidden
`_resource_pool_base`, which leaves no `resource_pool` node, so we alias it
(`_bare_resource_pool`), as upstream already does for `@Pool`/`#Pool`. xxmi-lang reads
`resource_pool` nodes as pool references.

### 1. `,` ends a custom resource identifier (upstream since 0.9.4)

- **Construct:** `store = $store_temp, Resource.UAV, 7` (ZZMI `Libraries/HP bar/hp.ini`).
  The external scanner's `scan_custom_resource_identifier` read `.UAV,` as the resource name,
  so the `store` argument list never closed.
- **DLL source:** `DirectX11/CommandList.cpp`, `ParseStoreCommand` reads arguments with
  `CommandArgumentReader`; `CommandArgumentReader::GetTokenInternal` stops a token at `,`
  outside brackets (`PeekMode::Token`, declared in `CommandList.h`).
- **Fix:** `src/scanner.c`, `,` is a terminal in `scan_custom_resource_identifier`.
  Section names already exclude `,` (`custom_section_name` in `grammar.js`).
- **Test:** `test/corpus/xxmi.txt`, "XXMI: store with custom resource source".

### 2. `DXGI_FORMAT_*` and `D3D11_BIND_*` operands end at identifier characters (upstream since 0.9.4)

- **Construct:** `($format == DXGI_FORMAT_R16_TYPELESS || $format == DXGI_FORMAT_R16_FLOAT)`
  (ZZMI `Libraries/SlotFix/Matches.ini`). `_resource_format` was `/DXGI_FORMAT_.+/`, which ate
  the rest of the line (`)`, `||`, …), so the whole file failed to parse. `bind_flag` had the same
  pattern.
- **DLL source:** `DirectX11/CommandList.cpp`, `tokenise()` ends a non-prefixed operand at
  `FindIdentifierTokenEnd` (`is_identifier_char`: `[a-z0-9_]`, case-insensitive).
- **Fix:** `grammar.js`, `_resource_format: /DXGI_FORMAT_[a-z0-9_]+/i` and
  `bind_flag: /D3D11_BIND_[a-z0-9_]+/i`.
- **Test:** `test/corpus/xxmi.txt`, "XXMI: DXGI format and bind flag operands end at identifier
  characters".
- **Note:** the doc listed this gap as "multi-segment namespace?". `namespace = SlotFix\Matches`
  parses fine; the format operand was the cause.

### 3. A pool without an index is a resource operand (upstream since 0.9.4, alias re-applied)

- **Construct:** `Poolt = null` (ZZMI `Libraries/SlotFix/SlotFix.ini`, line 983). The same gap
  broke `PoolFoo->Size`. `resource_pool` always required an `[index]`; only `@PoolFoo`/`#PoolFoo`
  allowed the bare form.
- **DLL source:** `DirectX11/CommandList.cpp`, `ResourceCopyTarget::ParseTargetPool`:
  "No pool index specified, treat target as non-evaluatable pool" (`ResourceCopyTargetType::POOL`),
  and "Treat #PoolName and PoolName->Size as POOL_SIZE".
- **Fix:** `grammar.js`, new hidden `_whole_resource_pool` (an alias of `_resource_pool_base` to
  `resource_pool`, so queries see the same node) in `_resource_operand` and
  `_limited_resource_operand`.
- **Test:** `test/corpus/xxmi.txt`, "XXMI: pool without an index targets the whole pool".
- **Note:** the doc attributed this gap to `$Poolt[*] = …`. The wildcard already parsed; the line
  before it was the cause.

### 4. A resource copy source may carry a member suffix (upstream since 0.9.4)

- **Construct:** `ResourceUIPlacementQuad = copy vb0->Region($offset, 4 * $stride)`
  (ZZMI `Libraries/TTLib/UIPlacement.ini`, line 203). `resource_usage_expression` only accepted a
  plain resource operand.
- **DLL source:** `DirectX11/CommandList.cpp`, `ResourceCopyTarget::ParseTarget` consumes "an
  optional resource member suffix (e.g. `->HashRegion(0, 16)` or `->Length`)" via
  `ResourceCopyTarget::ParseTargetMember` (member table: `->region`, `->hashregion`, …) before
  resolving the resource. `SpecialCopyBufferRegion` and the `cs-cb0 = ref vs-cb0->Region(...)`
  comment show the copy/ref use.
- **Fix:** `grammar.js`, `resource_usage_expression` accepts `property_access_expression` as its
  operand.
- **Test:** `test/corpus/xxmi.txt`, "XXMI: resource copy source with a member suffix".
- **Note:** the doc also listed `local $offset = vb0->Offset` and `ref PoolX[$slot]` near this
  error. Both already parsed and are kept in the test as regression cover.

### 5. Slot expressions and slot/pool ranges

- **Construct:** `ps-t[$i] = ResourceFoo`, `ps-t[0:2] = null`, `vs-cb[$first:$last] = null`,
  `ResourceFoo = copy ps-t[$i]`, `PoolFoo[$first:$last] = null`. These failed to parse, and the
  syntax error swallowed the rest of the section.
- **DLL source:** `DirectX11/CommandList.cpp`, `ResourceCopyTarget::ParseTargetSlotExpression`
  (slot types `o`, `vb`, `so`, `?s-t`, `ps-u`/`cs-u`, `?s-cb`, followed by `[expression]` or
  `[start:end]`; ranges only for `-t`, `-u`, `-cb`), `ResourceCopyTarget::ParseTargetPool`
  ("Pool range: PoolFoo[$a:$b], resources only") and `ResourceCopyTarget::ParseRangeBounds`.
  Added in XXMI-Libs-Package `34fa32f` (PR #55).
- **Fix:** `grammar.js`, new `slot_expression` (`slot_type` + `index_expression`) in
  `_resource_operand` and `_limited_resource_operand`; `_index_suffix` accepts a `start:end`
  range (fields `start`, `end`). Bounds take the same operands as a pool index (numbers,
  variables, runtime parameters); the DLL accepts any expression there. The grammar doesn't
  enforce which slot types take ranges.
- **Test:** `test/corpus/xxmi.txt`, "XXMI: slot expressions and slot/pool ranges".

### 6. `run` accepts the original-texture snapshot and restore commands

- **Construct:** `run = SnapshotOriginalTextures`, `post run = RestoreOriginalTextures`.
- **DLL source:** `DirectX11/CommandList.cpp`, `ParseCommandListGeneralCommands` compares the value
  with `snapshotoriginaltextures` / `restoreoriginaltextures` after the `run` branch falls through.
- **Fix:** `grammar.js`, `run_instruction` accepts `snapshotoriginaltextures` or `restoreoriginaltextures`,
  case-insensitive (`run_instruction_key_value`).
- **Note:** the DLL ignores the key, and a line without `=` has an empty value, so a bare
  `snapshotoriginaltextures` line does not match there. Only the `run` key is modeled.
- **Test:** `test/corpus/xxmi.txt`, "XXMI: run with snapshot and restore of original textures".

### 7. `ps->MatchTextures(Resource) = source`

- **DLL source:** `DirectX11/CommandList.cpp`, `ParseCommandListResourceCopyTargetDirective` and
  `parse_texture_override_operation` (pixel shaders only, custom resource candidate; both checked
  by the linter, not the grammar).
- **Fix:** `grammar.js`, `assignment_statement` accepts `shader_identifier -> property(arguments)`
  on the left, with a `resource_usage_expression` on the right. The property is restricted to
  `MatchTextures`; the shader stage stays open for the linter.
- **Test:** `test/corpus/xxmi.txt`, "XXMI: MatchTextures destination takes a resource".

### 8. Hash literals as member arguments

- **DLL source:** `DirectX11/CommandList.cpp`, `ParseHashToken` and `CommandArgumentReader::GetHash`
  (1 to 16 hex digits, with or without `0x`); `SyntaxTarget::ParseMemberArguments` (`MemberArg::Type::Hash`).
- **Fix:** `grammar.js`, `arguments` accepts `0x` hex literals (`hex_integer`). Un-prefixed hex is deliberately not
  modelled: it cannot be told apart from an identifier. Resource arguments
  (`->HammingDistance(ResourceB)`) and `->GetMatchFormat` already parsed.
- **Test:** `test/corpus/xxmi.txt`, "XXMI: hash literal and resource arguments of resource members".

### 9. Corpus cover only

Tests for `[Preset...]` sections, `unless_null`, shader target getters (`ps->cb_first_slot`, …)
and the expression functions in `function_tokens`; no grammar change was needed.

### 10. `run` takes the 1.3.2 initial-texture names

- **DLL source:** XXMI-Libs-Package v1.3.2 (`e2bca90e`), `DirectX11/CommandList.cpp:1339` and `:1342`
  (`snapshotinitialtextures`, `restoreinitialtextures`; v1.3.1 had `...originaltextures`).
- **Fix:** `grammar.js`, `run_instruction_key_value` matches `(?:snapshot|restore)(?:original|initial)textures`.
  The old names stay so per-version 1.3.1 specs still parse; the spec decides which one is valid.
- **Test:** `test/corpus/xxmi-1.3.2.txt`, "XXMI 1.3.2: run takes the initial-textures names and still the
  original ones".

### 11. `[Filter...]` sections and filter references

- **DLL source (v1.3.2, `e2bca90e`):** `DirectX11/IniHandler.cpp:67` (`{L"Filter", true}` section prefix),
  `:2210` `ParseFilterSection` (`match_format`, `match_dhash`, `match_confidence`) and `:2246`
  `ParseFilterSections`; `:2286` `ParseCommandListResourceFilterTargetDirective` is tried for every command
  list line. `DirectX11/CommandList.cpp:6486` `ResourceFilterTarget::ParseTargetPrefix` (`@FilterFoo`),
  `:6498` `ParseTargetMember` (`->format`, `->confidence`), `:6515` `ParseTarget` (name must start with
  `filter` and have at least one more character; `null` as a source), `:6632` `parse_filter_target_copy_source`
  and `:6718` `ParseCommandListResourceFilterTargetDirective` (`FilterFoo = null`, `= ref FilterBar`),
  `:5239` `parse_resource_filter` (a filter as an expression operand), `:8508` and `:8714`
  (`MemberArg::Type::Filter` for `->HammingDistance(FilterFoo)`).
- **Fix:** `src/scanner.c` gets a `FILTER_HEADER_PREFIX` token (`Filter`) next to the `Resource`/`Pool`
  prefixes; the suffix after it reuses `SUFFIXED_RESOURCE_HEADER`. The scanner refuses `filter_index`
  (the TextureOverride/ShaderOverride key, `IniHandler.cpp:2632`) so that key stays a setting statement.
  `grammar.js`: `setting_section_header` accepts the prefix, and a new `filter` node
  (`filter_prefix` + `section_identifier`) joins `_resource_operand` and `_limited_resource_operand`, which
  covers filter assignments, `@FilterFoo`, `FilterFoo->format` and filter arguments. The keys of a
  `[Filter...]` section are ordinary setting statements.
- **Removed constructs:** `match_format`/`match_dhash`/`match_confidence` in `[Resource]` (removed at
  `IniHandler.cpp`) are plain setting keys and `->getmatchformat` a plain `resource_property`, so there
  were no dedicated rules to drop; the `->MatchTextures(...)` rules (change 7) stay for 1.3.1 specs.
- **Test:** `test/corpus/xxmi-1.3.2.txt`, "Filter sections", "filter assignment, comparison and members" and
  "filter_index stays a setting key".

### 12. `ps-t[FilterFoo]` slot filtering

- **DLL source (v1.3.2, `e2bca90e`):** `DirectX11/CommandList.cpp:8928` `ResourceCopyTarget::ParseTargetSlotExpression`
  tries the bracket contents as a filter (`:8977`, `SLOT_FILTER`) before an expression or range;
  `:9832` `parse_slot_filter_operation` warns that only `ps-t` slots work, which the linter checks, not the
  grammar.
- **Fix:** `grammar.js`, the `index_expression` of a `slot_expression` may be a `filter`. `src/scanner.c`,
  `]` ends a custom resource identifier (section names cannot contain it), otherwise `FilterFoo]` was read
  as one name.
- **Test:** `test/corpus/xxmi-1.3.2.txt`, "XXMI 1.3.2: slot filter in a ps-t slot".

### 13. Hex and binary numeric literals

- **Construct:** `local $x = FRAME_NUMBER & 0xFF` and `global locked $s = 0b111` (EFMI `SpatialIdentification.ini`).
- **DLL source (`8bd31f7`):** `DirectX11/CommandList.cpp:4353` `ParseFloatToken`: `0b` (lowercase only) followed
  by 1 to 64 binary digits (`IniHandler.cpp:1035` `ParseBinaryLiterals`, which rejects a 65th digit), otherwise
  `wcstof`, which takes `0x`/`0X` integers and hex floats (`0x1.8p3`). The expression tokenizer starts a
  literal at a digit or `.` (`CommandList.cpp:5096`) and a sign is a unary operator. `[Constants]` values go
  through `wcstof` and then the expression parser (`IniHandler.cpp:1179` `ParseFloatValue`). Anything
  `wcstof` stops at becomes the next token, so `0xG`, `0b2` and `0B11` leave a stray word.
- **Fix:** `grammar.js`, two more alternatives of `numeric_constant`, so no new node.
- **Test:** `test/corpus/xxmi.txt`, the "hex and binary literals" and "malformed" cases.

### 14. Expressions in pool indexes and range bounds

- **Construct:** `ref PoolLods[$a * $b + $lod]`, `$PoolDebug[$base + 0] = $hash` (EFMI `MergedSkeleton.ini`).
- **DLL source (`8bd31f7`):** `CommandList.cpp:4268` `FindResourceCopyTargetTokenEnd` accepts any characters in
  balanced brackets; `:8771` `ParseTargetPool` parses the index text with `CommandListExpression` unless it is a
  plain number, and `:8755` `ParseRangeBounds` does the same for each bound; `:10000`
  `parse_pool_variable_operation` handles pool variable assignments.
- **Fix:** `grammar.js`, `_index_term` adds binary, unary, parenthesized and function expressions to the
  single-term bound; a lone term keeps its bare node. Change 38 does the same for slot indexes.
- **Test:** `test/corpus/xxmi.txt`, "pool index and range bounds are expressions" and "unterminated pool index".

### 15. `dump` options before the target

- **Construct:** `dump = buf Resource.Trace`, `dump = buf Resource\Game\WholePalette`; the grammar only took the
  target first.
- **DLL source (`34fa32f`):** `DirectX11/CommandList.cpp:1172` `ParseFrameAnalysisDump` hands the value to
  `parse_enum_option_string` (`util.h:306`), which splits on spaces and returns the first word that is no
  option (`FrameAnalysisOptionNames`, `globals.h:197`) as the target, wherever it stands.
- **Fix:** `grammar.js`, `dump_instruction_value_list` takes options before and after the target.
- **Test:** `test/corpus/xxmi.txt`, "dump with options before the target".

### 16. Any number of declaration flags

- **Construct:** `global persist locked $a = 1`, `locked persist global $b`; the grammar took at most two
  flags (`global` plus one of `persist`/`locked`).
- **DLL source (v1.3.4, `3f055399`):** `DirectX11/IniHandler.cpp:2495` `ParseConstantsSection` reads the flags with
  `parse_enum_option_string_prefix` over `VariableFlagNames` (`CommandList.h:126`), so `global`, `persist` and
  `locked` combine in any order; a line without `global` is no declaration.
- **Fix:** `grammar.js`, hidden `_global_flags` replaces the six two-flag rules. `global_declaration` and
  `global_initialisation` keep their node names and fields.
- **Test:** `test/corpus/xxmi.txt`, "any number of declaration flags" and "declaration flags need global".
- **Limit:** the DLL also accepts a repeated flag (`global global`); not modeled.

### 17. `preset = Foo` in command lists

- **Construct:** `preset = Foo`, `preset = PresetFoo`, `exclude_preset = Foo` as a line of a command list;
  it was a parse error in every command list section (it parsed in `[Key]` sections).
- **DLL source (v1.3.4, `3f055399`):** `DirectX11/CommandList.cpp:1296` `ParseCommandListGeneralCommands` takes
  `preset` and `exclude_preset` under any command list; `ParsePreset` (`:1009`) accepts the value with or
  without the `Preset` prefix, namespaced or not.
- **Fix:** `src/scanner.c`, `scan_section_header_prefix` decided between `Preset` and `Pool` from the second
  letter alone. At the start of a command list line only the pool prefix is valid, so `preset` was lexed as a
  prefix the parser could not take. Each prefix is now only chosen when the grammar expects it.
- **Test:** `test/corpus/xxmi.txt`, "preset instruction in a command list".
- **Limit:** after `preset =`, a `Preset` prefix or a namespace is not split off: the whole value is one
  `section_identifier` (`preset_prefix` and `namespace` appear only in the `run =` style).

### 18. Decimal literals as `wcstof` reads them

- **Construct:** `1e3`, `2E-5`, `.5e2`, `1.`, `1.e2`, and `infinity` in `[Constants]`; the grammar needed a
  fraction after the point and a signed exponent.
- **DLL source (v1.3.4, `3f055399`):** `DirectX11/CommandList.cpp:4353` `ParseFloatToken` hands a literal that
  starts at a digit or `.` (`:5100`) to `wcstof`: digits with an optional point, or a point and digits, then
  an exponent whose sign is optional and whose digits are required (`1e` leaves a stray `e`).
  `IniHandler.cpp:1179` `ParseFloatValue` does the same for `[Constants]` values, so `infinity` works there.
- **Fix:** `grammar.js`, one regex for the decimal alternative of `numeric_constant` (no new node), and
  `language_constant` takes `infinity`.
- **Test:** `test/corpus/xxmi.txt`, "decimal literals with an exponent or a bare point" and "decimal exponent
  needs digits".

### 19. Layout overrides and semantic names as member arguments

- **Construct:** `vb0->ElementFormat(BLENDINDICES, 0) = R16G16B16A16_FLOAT` and
  `vb0->ElementOffset("POSITION", 0) = 12` as assignment targets; the DLL's own comment uses the first form.
  Both members also parse as operands (`$a = vb0->ElementFormat(BLENDINDICES, 0)`).
- **DLL source (v1.3.4, `3f055399`):** `DirectX11/CommandList.cpp:10185` hands the target to
  `parse_layout_operation` (`:9911`), the only place the two members take effect. It accepts a literal `vbN`
  target only: no slot expression (`:9915`), no custom resource or pool, N from 0 to 31 (`:9046`). The
  semantic name is one argument token, bare or quoted, of `[A-Z_0-9]` up to 256 characters (`:9953`); the
  index is an expression. The value is a format name for `ElementFormat` (`:9928`) and a number read by
  `wcstof` for `ElementOffset` (`:9942`).
- **Operand form:** `ParseTargetMember` (`:8717`) declares both members with (`String`, `Unsigned`)
  arguments for any resource target, so `CommandListOperand::parse_target` (`:6138`) takes them as operands
  and the evaluator returns `0.0` for them (`:3231`). The DLL does not reject it, so the grammar accepts it.
- **Fix:** `grammar.js`, two `assignment_statement` alternatives for the target forms, with the hidden
  `_vertex_buffer_slot` (`vb0` to `vb31`, still a `buffer_variable`); `arguments` accepts `string`, and the
  D3D9 `shader_semantic` names no longer need a trailing index (`POSITION` is `POSITION0`). No new node type.
- **Test:** `test/corpus/xxmi.txt`, "ElementFormat and ElementOffset take a semantic name", "member argument
  string must close", "ElementFormat and ElementOffset as assignment targets" and the layout override
  negatives (other slots, custom resources, values of the wrong kind).
- **Limit:** a bare name that is no HLSL semantic must be quoted; a bare word is not accepted in the general
  expression grammar. The argument count and kinds are not checked, as for every other member.

### 20. Hyphen in the first namespace segment

- **Construct:** `$\Mod-Name\var = 1`, `$a = $\Mod-Name\var - 1`; the namespace scan ended at `-`.
- **DLL source (v1.3.4, `3f055399`):** `DirectX11/CommandList.cpp:4167` `NamespaceScanner`: the parent
  namespace segment (between the first and second `\`) "may contain arbitrary characters"; nested segments take
  identifier characters and periods only, "hyphens are excluded because they may be interpreted as the minus
  operator". The final name is `[a-z_0-9]+`.
- **Fix:** `src/scanner.c`, `scan_namespace_res_body` continues over `-` until it has seen a closing backslash.
  Spaces in the parent segment already worked.
- **Test:** `test/corpus/xxmi.txt`, "hyphen in the first namespace segment" and "hyphen in a nested namespace
  segment" (still an error, as in the DLL).

### 21. Hyphens and spaces in `$Pool` variable names

- **Construct:** `$a = $Pool\ns\chars_UTF-8[$index]`, `$PoolFoo-Bar[$i] = 1`, `$Pool\my mod\Foo[$i] = 1`,
  `$Pool\Mod-Name\Foo[$i]`. All were read as plain variables followed by garbage.
- **DLL source (v1.3.4, `3f055399`):** `DirectX11/CommandList.cpp:5128` (the "loose pool variable identifier
  match with hyphens, brackets and UTF-8", with the example `$Pool\path like\namespace\chars_UTF-8[$index]`)
  takes the token end from `FindResourceCopyTargetTokenEnd` (`:4268`): hyphens are name characters, a
  `->` is part of the token, and the first namespace segment (from the first backslash) may hold any
  character, spaces included. Whitespace elsewhere ends the token.
- **Fix:** `src/scanner.c`, `scan_not_pooled_variable_lookahead` (the lookahead that decides whether
  `$Pool...` is a pool variable) no longer stops at `-` and reads the first namespace segment unconditionally.
  Pool operands without `$` already took hyphens and spaces.
- **Test:** `test/corpus/xxmi.txt`, "hyphens and spaces in pool variable names" and "space outside the
  namespace ends a pool variable".

### 22. Spaces in directory and glob values

- **Construct:** `include_recursive = My Mods`, `exclude_recursive = *Some Folder*`, `cache_directory = My Cache`.
  Only values with a separator or an extension (`Some Folder\a b.ini`) parsed; a bare name with a space was
  `free_text` followed by stray words.
- **DLL source (v1.3.4, `3f055399`):** a value is the rest of the line, trimmed at both ends only
  (`IniHandler.cpp:568` `ParseIniStream`). `ParseIncludedIniFiles` (`:1510`) joins it to the namespace path and
  opens it as a path (`include`, `include_recursive`); `exclude_recursive` goes through
  `globbing_vector_to_regex`. Neither splits on spaces.
- **Fix:** `grammar.js`, `_specific_directory_value` takes a new hidden `_spaced_free_text` (words separated by
  blanks), aliased to `path_key_value` as the single-word form already is. A value with an extension and a
  space (`a b.ini`) now reads as `path_key_value` instead of `file_key_value`: both fit and the tie goes to the
  new rule; xxmi-lang reads neither.
- **Test:** `test/corpus/xxmi.txt`, "spaces in directory and glob values of [Include]".

### 23. Replace sections under any `Pattern`-prefixed parent

- **Before:** `[ShaderRegexFoo.PatternB.Replace]` was read as a plain command list section, so its body errored.
- **DLL source (v1.3.4, `3f055399`):** `ParseShaderRegexSections` (`IniHandler.cpp:2988`) matches the middle name with
  `_wcsnicmp(..., L"Pattern", 7)` for `.Replace`, while the plain pattern section needs the exact name (`:2972`).
- **Fix:** `src/scanner.c`, `scan_for_regex_suffix` accepts a word starting with `pattern` before a `.`. No node changes.
- **Test:** `test/corpus/xxmi.txt`, "Replace sections under any Pattern-prefixed parent".

### 24. Highlight coverage for operators, slots, flags and formats

- **Before:** `highlights.scm` left unscoped the unary operator of static expressions (`condition = !$a` in
  `[Include]`), the `ps-t[..]` slot of `checktextureoverride`, `D3D11_BIND_*` flags, `DXGI_FORMAT_*` operands
  and the `condition` key outside `[Include]`.
- **Fix:** `queries/highlights.scm` captures them. `grammar.js`, `identifier` aliases its hidden
  `_resource_format` token to `resource_format` so the query can reach it.
- **Node types:** `identifier` now holds a named `resource_format` child for `DXGI_FORMAT_*` operands (it was an empty
  node). No xxmi-lang code reads `identifier`, `resource_format` or `bind_flag`.
- **Test:** `test/corpus/xxmi.txt`, "DXGI format and bind flag operands end at identifier characters" (expected output updated).

### 25. Signed resource flags

- **Construct:** `match_cpu_access_flags = +write -read`, `match_bind_flags = +shader_resource -render_target`; every
  signed form was an error, on its own or in a list.
- **DLL source (`9c6b40d`):** `parse_masked_flags_field` (`IniHandler.cpp:3331`) splits at spaces and strips one leading
  `+` or `-` from each flag. `match_bind_flags`, `match_cpu_access_flags` and `match_misc_flags` use it (`:3433`).
  The names come from `CustomResourceBindFlagNames` (`CommandList.h:522`), `ResourceCPUAccessFlagNames` and
  `ResourceMiscFlagNames` (`ResourceHash.h:755`, `:782`).
- **Fix:** `grammar.js`, a hidden `_signed_resource_flag` token lists those names after a sign. It is aliased to the
  existing `fixed_value` and `fixed_setting_key_value` nodes, whose text then includes the sign.
  Only the three keys above take it, through the hidden `_masked_flags_value`, which needs whitespace between flags.
- **Test:** `test/corpus/xxmi.txt`, "signed resource flags", "spacing and key case of signed resource flags" and
  "signs before other setting values stay expressions". These stay errors, as in the DLL: "a resource flag sign must touch
  the flag name", one test per glued form (`+write-read`, `write-read`, `write+read`, `-readwrite`, `+readonly`) and
  signed flags on other keys.
- **Limit:** the grammar accepts what the DLL rejects in three cases: tabs or double spaces between flags, unknown
  unsigned names and duplicate flags. The names form one list for the three keys, so a flag of another key's table parses too. xxmi-lang
  checks each flag against the table of its key.

### 26. Comma lists of numbers in settings

- **Construct:** `iteration = 1,2,3`, `iteration = 1, 2, 3` in `[TextureOverride*]`, `filter_refresh_rate = 60, 59` in
  `[Device]`. The error also swallowed the next line. Key sections already took such lists.
- **DLL source (`9c6b40d`):** `parse_texture_override_common` (`IniHandler.cpp:3264`) and `LoadConfigFile` (`:4718`) read
  up to 10 integers with `swscanf_s(L"%d,%d,...")`. `%d` skips blanks after a comma and takes a sign and leading zeros.
  A blank before a comma, an empty item, a hexadecimal number and a fraction each stop the scan. For `iteration` a number
  below 1 also ends the list (`:3278`; change 41 tells the keys apart). No other key is read this way.
- **Fix:** `grammar.js`, a hidden `_integer_list` that only these two keys take: the value holds one
  `numeric_constant` per number, 10 at most. A list must start as another token than a general number, so the parser
  reads both keys twice (a conflict on `_integer_list_key`), once per kind of value.
- **Test:** `test/corpus/xxmi.txt`, "comma lists of numbers" and "spacing, signs and length of comma lists". One error test
  per form that the DLL cuts short, from "a blank before a comma in a comma list" to "an eleventh number in a comma
  list", and one for a list on another key.
- **Limit:** a trailing comma (`1,2,`) is accepted, because the DLL still reads every number.
  Single values such as `iteration = 0x10` or `1.5` stay valid here, although the DLL reads only their first digits;
  xxmi-lang reports them.

### 27. One-character namespaces

- **Construct:** `namespace = A`, `namespace = A\B`; the whole declaration was an error.
- **DLL source (`9c6b40d`):** `ParseIniPreamble` (`IniHandler.cpp:482`) takes any value, with no minimum length.
- **Fix:** `grammar.js`, `namespace_regex` needs one character in its first segment instead of two. The scanner already
  read references such as `$\A\x`.
- **Test:** `test/corpus/xxmi.txt`, "one-character namespace" and "longer namespaces keep their spaces and segments".

### 28. Operator field on static unary expressions (upstream `0fb4475`)

- **Fix:** `static_unary_expression` names its sign with an `operator` field, as `unary_expression` does. Only this part
  of the upstream commit is taken; change 14 already covers index expressions here.
- **Test:** none: corpus trees do not show fields of anonymous nodes. `src/node-types.json` lists the field.

### 29. File names without a usual extension

- **Construct:** `filename = body-shared`, `filename = body.001`, `filename = a b c`, `include_recursive = Mods\`,
  `filename = \\server\Mods\body.dds`, `cs = body`; each was an error, although `body-shared.dds` and
  `Mods\body-shared` were not.
- **DLL source (`9c6b40d`):** these keys are read as strings and used as a file name, whatever the text is: `filename`
  (`IniHandler.cpp:2063`), `vs` to `cs` of `[CustomShader*]` (`:4328`), the directory keys and `user_config` of
  `[Include]` (`:1504`, `:1587`), `proxy_d3d11` (`:4664`), `override_directory` (`:4745`), `cache_directory` (`:4759`),
  `target` (`D3D11Wrapper.cpp:69`), `loader` (`DLLMainHook.cpp:271`), `module` and `launch`
  (`Injector.cpp:352`, `:393`). `launch` goes to `ShellExecute`, which also opens URLs; the other keys need a name that
  Windows allows.
- **Fix:** `grammar.js`, hidden `_file_name` and `_loose_path` tokens, aliased to `file_key_value` and
  `path_key_value`. The parser reads these keys twice (a conflict on `_file_name_key`), and the new reading only counts
  where the old one fails. So `body`, `my body`, `1 - 2` and `null` keep their nodes.
  `launch` also takes a hidden `_url` token, aliased to `path_key_value`. `loader` shares one token with the
  `[Loader]` header, because the lexer takes a word for one token only.
- **Test:** `test/corpus/xxmi.txt`, "file names without a usual extension", "file names that are also another value
  keep their nodes", "file names with a dollar or an equals sign, and URLs to launch" and "loader values without an extension
  keep the [Loader] header". Error tests cover each character that Windows forbids in names, names on the next line, URLs
  on another key and other keys.
- **Limit:** `;` starts a comment in a name, although the DLL keeps it; in a URL, only a `;` after a blank does.

### 30. Syntax errors end with their line

- **Before:** an error such as `match_bind_flags = +writer` or `write+` could take in the next line, whose statement was
  then missing from the tree.
- **DLL source (`9c6b40d`):** `ParseIniStream` (`IniHandler.cpp:568`) reads line by line, so a bad line never affects the next.
- **Fix:** `src/scanner.c`, the external scanner returned no token during error recovery. It now returns the line end,
  except at the end of the file. Trees without an error do not change; an `ERROR` node can now include its line break.
- **Test:** `test/corpus/xxmi.txt`, "a syntax error ends with its line".
- **Limit:** a line with several errors can give more, but smaller, `ERROR` nodes than before.

### 31. Comma at the end of a key section list

- **Construct:** `$swapkey = 0,1,` in a `[Key*]` section, also on ini params, `transition`, `transition_type` and their
  `release_` forms, `condition` and `run`; it was an error.
- **DLL source (`9c6b40d`):** `KeyOverrideCycleParam::next` (`Override.cpp:108`) steps over the comma after an item and
  stops at the end of the text, so a comma at the end adds no item. `delay`, `wrap` and the other keys hold one value.
- **Fix:** `grammar.js`, the four lists of key sections take a trailing separator. `src/scanner.c` looked only for the
  line end where one may come; after a comma, a `CommandList` or `Resource` name may come too.
- **Test:** `test/corpus/xxmi.txt`, "a key section's list can end in a comma". Error tests cover a comma on `delay` and in
  a `[Preset*]` section.
- **Limit:** only `type = cycle` reads lists, and the grammar does not look at `type`: xxmi-lang reports the comma in other
  key sections.

### 32. Blank items in a key section list

- **Construct:** `$swapkey = 0,,1`, `$swapkey = ,1`, `$swapkey = 0,1,,` and `$swapkey = ,` on the keys of change 31; each
  was an error, or gave a `MISSING` number.
- **DLL source (`9c6b40d`):** `KeyOverrideCycleParam::next` (`Override.cpp:108`) returns the text up to the next comma,
  even when it is empty. A blank item leaves the variable as it is in that step (`Override.cpp:315`).
- **Fix:** `grammar.js`, `cycle_list` takes any number of commas before, between and after the items. A blank item has no
  node, so a list of commas alone has no named children.
- **Test:** `test/corpus/xxmi.txt`, "any item of a key section's list can be blank". Error tests cover blank items on
  `delay` and in a `[Preset*]` section, and a value without items or commas.
- **Limit:** as in change 31, xxmi-lang reports blank items outside `type = cycle`.

### 33. Expressions as the offset of an indirect draw

- **Construct:** `drawinstancedindirect = ResourceA, $offset` or `ResourceA, ($i + 1) * 16`, also on
  `drawindexedinstancedindirect` and `dispatchindirect`; only a whole number was accepted.
- **DLL source (`9c6b40d`):** `ParseDrawCommandArgs` (`CommandList.cpp:1067`) reads everything after the first comma as an
  expression.
- **Fix:** `grammar.js`, the parser reads these keys twice (a conflict on `_drawindirect_key`), and the new reading
  only counts where the old one fails. So a whole number keeps its nodes.
- **Test:** `test/corpus/xxmi.txt`, "an indirect draw takes any expression as its offset". Error tests cover a missing
  offset and a second one.

### 34. Copy options when assigning a command list

- **Construct:** `CommandListB = copy CommandListC`, `CommandListB = ref null`; only `ref` and `reference` before a
  command list were accepted.
- **DLL source (`9c6b40d`):** `ParseCopyCommandListCommand` (`CommandList.cpp:948`) skips every resource copy option before the
  name. An option other than `ref` only logs a warning, and the command still works.
- **Fix:** `grammar.js`, the source of the assignment takes any number of `resource_modifier`, aliased to
  `proxy_modifier` as `ref` was.
- **Test:** `test/corpus/xxmi.txt`, "a command list copy takes the resource copy options". Error tests cover a missing
  source and a resource as the source.
- **Limit:** the DLL also takes any other word as the source and then clears the command list, as `null` does. That is a
  mistake in the mod, so it stays an error here.

### 35. `drawauto` with a value

- **Construct:** `drawauto = 1`, `drawauto = from caller, 0`; only the bare word was accepted.
- **DLL source (`9c6b40d`):** `ParseDrawCommand` (`CommandList.cpp:1110`) never reads the value of `drawauto`.
  `ParseIniKeyValLine` (`IniHandler.cpp:514`) drops the line when the value is empty.
- **Fix:** `grammar.js`, `drawauto_instruction` takes an optional value as `free_text`.
- **Test:** `test/corpus/xxmi.txt`, "drawauto takes any value". An error test covers an empty value.
- **Limit:** the bare word keeps its nodes, although the DLL reports it as an unrecognised entry.

### 36. Commas in the names of command lists and custom shaders

- **Construct:** `run = CommandListA,B` for a section `[CommandListA,B]`; the name ended at the comma.
- **DLL source (`9c6b40d`):** `FindExplicitCommandListSection` (`CommandList.cpp:897`) looks the whole value up as a name, and
  `ParseRunShader` does the same. Only `KeyOverrideCycleParam::next` (`Override.cpp:108`) splits `run` at commas.
- **Fix:** `grammar.js`, `custom_section_name` allows a comma. The list in key sections keeps the old token
  (`_listed_commandlist`).
- **Test:** `test/corpus/xxmi.txt`, "a section name can hold a comma". An error test covers the list of a key section.
- **Limit:** the grammar does not look at `type`, so `run = CommandListA,B` in a `[Key*]` section without `type = cycle`
  stays an error here, although the DLL reads one name; xxmi-lang drops it when that section exists.

### 37. Numbers as element formats

- **Construct:** `vb0->ElementFormat(POSITION, 0) = 6`; only a format name was accepted.
- **DLL source (`9c6b40d`):** `parse_layout_operation` (`CommandList.cpp:9928`) calls `ParseFormatString` with
  `allow_numeric_format`, which reads a decimal number first (`util.h:537`).
- **Fix:** `grammar.js`, the value is a `resource_format` or an `integer`, as for `MatchTextures`.
- **Test:** `test/corpus/xxmi.txt`, "an element format can be a number".

### 38. Expressions as slot indexes

- **Construct:** `ps-t[$a + 1] = ResourceA`, `clear = ps-t[$a+1]`; only a single term or a range was accepted.
- **DLL source (`9c6b40d`):** `ParseTargetSlotExpression` (`CommandList.cpp:8939`) reads the text in the brackets as a
  filter first, then as any expression.
- **Fix:** `grammar.js`, `slot_expression` takes `_index_term` as a pool index does. A lone term keeps its bare node.
- **Test:** `test/corpus/xxmi.txt`, "a slot index is any expression". An error test covers an unfinished expression.
- **Limit:** `ParseClearView` (`CommandList.cpp:767`) splits `clear` at every space, so the DLL rejects
  `clear = ps-t[$a + 1]`; xxmi-lang reports it.

### 39. Resource members as indexes

- **Construct:** `ps-t0 = PoolA[ps-t0->Width]`; a member was accepted only inside a longer expression.
- **DLL source (`9c6b40d`):** `ParseTargetPool` (`CommandList.cpp:8782`) and `ParseTargetSlotExpression` (`:8939`) read
  the index as any expression. `ParseTargetMember` only looks for a member at the end of the whole target.
- **Fix:** `grammar.js`, `_index_term` takes a `property_access_expression`.
- **Test:** `test/corpus/xxmi.txt`, "a resource member as an index". An error test covers a missing member name.
- **Limit:** a pool with `pool_index_type = static` takes plain numbers only; the grammar does not look at the pool's section.

### 40. Negated fields in match conditions

- **Construct:** `match_height = !width`; the `!` was an error in front of a field name.
- **DLL source (`9c6b40d`):** `parse_fuzzy_numeric_match_expression` (`IniHandler.cpp:3121`) takes `!` before a number or a
  field name, as it takes `<`, `>`, `<=`, `>=` and `=`.
- **Fix:** `grammar.js`, the `!` before a field is the literal that expressions use. As a part of the `fuzzy_operator`
  regex it was never matched, because the lexer prefers the literal. `!1920` keeps its `static_unary_expression`.
- **Test:** `test/corpus/xxmi.txt`, "a negated field in a match condition". An error test covers `!=`.

### 41. Zero and negative numbers in `filter_refresh_rate`

- **Construct:** `filter_refresh_rate = 60,0,59`; a number below 1 was an error, as on `iteration`.
- **DLL source (`9c6b40d`):** `LoadConfigFile` (`IniHandler.cpp:4718`) keeps every number that `swscanf_s` reads. Only
  `parse_texture_override_common` (`:3278`) stops at a number below 1, for `iteration`.
- **Fix:** `grammar.js`, `integer_list` builds one list per key, each with its own number, and the parser reads each key
  twice (conflicts on `_iteration_key` and `_filter_refresh_rate_key`).
- **Test:** `test/corpus/xxmi.txt`, "a refresh rate list takes zero and negative numbers". Error tests cover a hexadecimal
  number and a blank before a comma; `iteration = 1,0` and `iteration = 1,-2` stay errors.

### 42. UAV slots above 9

- **Construct:** `cs-u10 = ResourceA`, `ps-u63 = null`; only one digit was read after `ps-u` and `cs-u`.
- **DLL source (`9c6b40d`):** `ParseTargetPipelineSlot` (`CommandList.cpp:9016`) takes a number below
  `D3D11_1_UAV_SLOT_COUNT`, which is 64.
- **Fix:** `grammar.js`, the slot takes up to three digits, as `ps-t` does.
- **Test:** `test/corpus/xxmi.txt`, "UAV slots above 9". An error test covers `vs-u10`: only `ps` and `cs` have these slots.
- **Limit:** the grammar takes numbers past the last slot (`ps-u64`, `ps-t200`); xxmi-lang reports them.

### 43. Lone resources and parameters as indexes

- **Construct:** `ps-t[ps-t0] = ResourceA`, `ps-t[ResourceA] = ResourceB`, `ps-t0 = PoolA[x]`; they were accepted only in
  parentheses or inside a longer expression.
- **DLL source (`9c6b40d`):** `ParseTargetPool` (`CommandList.cpp:8782`) and `ParseTargetSlotExpression` (`:8939`) read
  the index as any expression, and `tokenise` (`:5020`) takes these operands with or without parentheses.
- **Fix:** `grammar.js`, `_index_term` takes the resource operands, `ini_parameter` and `shader_identifier`. A filter
  stays outside of it: a slot index keeps its shape from change 12, and `_index_suffix` lists the filter itself.
- **Test:** `test/corpus/xxmi.txt`, "a lone resource or parameter as an index". An error test covers two resources.
- **Limit:** `inf` and `nan` are still accepted only inside a longer expression.
