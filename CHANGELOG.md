# Changelog

## v0.1.0 (2026-12-31)

- Initial pure Blood (`v0.0.26`) port of `phonenumber 0.3.10+9.0.33` (Google `libphonenumber` 9.0.33 metadata).
- Complete coverage of all **254 territories** (all 245 CLDR ISO-3166 alpha-2 countries + all 9 non-geographical `001` calling codes) packed into ~108.5 KB of read-only static tables with O(1) calling-code lookup.
- Zero-allocation precompiled digit-regex bytecode engine (`pattern.blood`) preserving exact leftmost-first greedy PCRE / Rust-`regex` semantics.
- Full parser (`parse`, `parse_fixed`, `parse_str`): RFC 3966 `tel:` URIs (`;ext=`, `;phone-context=`, `;isub=`), vanity alpha-to-digit normalization, Unicode/fullwidth decimal digit normalization, IDD/international prefix stripping, national prefix & carrier code transforms, and strict ITU-T E.164 length bounds.
- Validator & classifier (`is_viable`, `is_valid`, `is_possible`, `is_possible_with_reason`, `number_type`, `country_id`).
- Formatter (`format`, `format_into`, `format_fixed`, `format_fixed_into`) across all 4 modes (`E164`, `International`, `National`, `Rfc3966`) with national prefix, carrier code, and preferred extension prefix rules.
- Proven `@budget(max_heap_allocs: 0)` across all hot paths (`parse_fixed`, `is_viable`, `is_valid`, `is_possible`, `number_type`, `country_id`, `format_into`, `format_fixed_into`), plus `std.Tape` round-trip and hostile UTF-8 fuzz tests.
