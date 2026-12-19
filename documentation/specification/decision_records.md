# Decision Records

## 18082026 - Initial Specification

- `UPPERCASE` keywords
  - help humans develop a visual pattern
  - Emphasize its meaning against an LLM

## 11122026 - Collections and canonical spellings

- Add `Iterable[T]` alongside `Array[T]` for traversal without requiring storage, indexing, a length or repeatable traversal.
- Retain `Array[T]` for stored sequences.
- Remove built-in aliases `Char`, `Int`, `UInt`, `UFloat` and `Bool`. Use `Character`, `Integer`, `UnsignedInteger`, `UnsignedFloat` and `Boolean`.
- Remove `FUNC`. Use `FUNCTION` for free functions.

## 11122026 - Named enums and language version 0.4

- Introduce `ENUM` with one or more public named `CASE` members. Case names are unique within each enum and declaration order carries no numeric meaning.
  - Keep payloads, backing values and enum methods outside this initial feature.
- Set the language revision to `0.4`, including named enums, `Iterable` and canonical spellings without aliases. New imports and maintained examples use `VERSION 0.4`.
- Keep the binary build version separate from the language revision.
