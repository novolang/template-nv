# Changelog

All notable changes to template-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2 — 2026-12-02

### Changed

- `tmplspec.int_digits` and `tmplpy.hex_text` take their digits from `ascii.hex_digit`, and the digit scans of `tmplpy` and `tmplrust` are `ascii.is_digit`, in place of the private `digit_char` and two range tests, 16 lines removed, 4 added.  Every digit passed is below 16, so the text is the same.  No signature or answer changed.  The device probe is 10,620 B before and after.
- The `novo` floor is `>= 0.26.10`.

## 0.1.1 — 2026-11-29

### Changed

- The name and digit tests of the format-spec, printf, `${}`, Python and Rust-style parsers call `ascii.is_digit`, `ascii.is_ident_start` and `ascii.is_ident`: the private `is_digit_byte`, `is_ident_start`, `is_ident_byte`, `is_letter_byte` and `is_name_byte` are gone, 32 lines.  No signature of the package and no answer changed.  The image of the probe is 12 bytes smaller on `nrf52-qemu`.  The package needs novo-lang 0.26.3 or later, the release that carries the `ascii` calls.

## 0.1.0 — 2026-11-03

### Changed

- Internal: ladders rewritten as `match`, ASCII codes written as character literals, errors propagated with `!`, and the field, count and type-letter lookups answer an optional instead of -1. The `-1` that public functions answer for no value is unchanged.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-13

The implementation. Every `todo()` under `src/` is a body, every doc
example compiles under `novo doc`, and `tests/embedded_probe.nv` builds
the device half for a Cortex-M4. `stability` moves from `draft` to
`experimental`, and the toolchain floor from `>= 0.8.9` to `>= 0.20.2`
— the compiler this release was verified against.

### Added

- The bodies of all seven modules: the one specification and its
  padding arithmetic, the three parsers, the one renderer, the
  substitution, the value tree, and the refusals with the byte each one
  is at.
- `tests/template_nv_edge_tests.nv` — 19 tests over the edges the four
  suites below leave: which letters each dialect has, what a count from
  an argument means, where a refusal points, and the round trip a
  print-and-parse performs.
- `tests/template_nv_cover_tests.nv` — 29 tests over every conversion
  of every dialect, every refusal that carries a byte offset, and the
  device arithmetic the probe otherwise only builds.

### Changed

- **`%#g` of a whole number keeps the point.** `%#g` of `100000.0` is
  `100000.`, not `100000`: the alternate form's whole content is a
  point, and a count of zero decimals had been dropping the one case
  where there is nothing else to keep. gcc and CPython agree, and the
  value is pinned in the cover suite.
- **Rust's `{:0$}` is a width from argument zero**, not the zero flag
  followed by a letter. rustc 1.99.0 renders `{:0$}` of `42` as a
  42-column field and so does this package; the brace parser's zero
  flag now asks the same lookahead that separates `{:x}` from a named
  width.
- **A C text field is padded on the left, a brace dialect's on the
  right** — the one default the three dialects do not share. The
  behaviour was already the reference's; the rule is now stated in the
  README's list and pinned by the edge suite.
- The suites' `== false` and `== true` comparisons are written as
  `not` and as the bare predicate, which is the form `novo lint` asks
  for. No assertion changed its meaning.

### Known

- **`{d[1]}` on a map is an index, not the key `1`.** Python reads an
  all-digits subscript as a key; this package reads it as an index and
  refuses with `TmplIndexOutOfRange` where the map has no such index.
  The value tree knows which of the two a subscript is, and a key that
  happens to be spelled `1` is reached as `{d[one]}`.
- **A boolean is not a number.** C's `printf` takes one as `1`; here
  `TmplBool` is deliberately outside `tmplval.is_numeric`, so `%d` of
  one is a refusal rather than a digit.
- **The C length modifiers are parsed and ignored.** `%lld`, `%zu` and
  `%Lf` render as `%d` and `%f` do, because this language has one
  integer width and one float width; `tmplprintf.has_length_modifier`
  is how a caller asks whether a format string relied on another.
- **The argument count is checked before a byte is rendered**, and
  `%n` is refused by name. C does neither, and both are the shape of
  the bug class this package exists to not have.

## 0.0.5 — 2026-10-28

The dependency requirement is raised: `numfmt-nv` from ^0.1.1 to ^0.2.1.  The newest version of each builds with no migration warning under the 0.22.0 compiler, and the older one drew E2050, E2052 or E2055 warnings into this package's build.  No signature and no behaviour changed.

## 0.0.4 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.3 — 2026-09-25

The lock names numfmt-nv 0.1.3, whose writers declare their buffer
parameter `var`, so a build of this package under toolchain 0.10.0 no
longer reports that dependency's earlier release.  No declaration of
this package changed.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `tmplspec` — `TmplSpec`, the one format spec three dialects parse
  into, with `check_for` saying which of them can spell a given one,
  and the padding arithmetic as integer algebra at `@tier(embedded)`.
- `tmplsub` — `${name}`, `{{name}}` and `{name}` with the syntax, the
  escape and the missing-name policy as values.
- `tmplprintf` — C's dialect, with the argument count checked before a
  byte is rendered and `%n` refused by name.
- `tmplpy` — Python's `str.format` mini-language: field paths,
  conversions, and one level of nesting.
- `tmplrust` — Rust's `format!` spec, and `translate` between all
  three.
- `tmplval` — the value tree a field path walks.
- `tmplerr` — every refusal with the byte it is at, and
  `is_format_fault` to tell a bad string from a bad call.

### Known

- **`TmplSpec` is the load-bearing interface.** `%-08.3f`,
  `{:<08.3f}` and `{:<08.3}` are one decision written three ways, so
  there are three parsers and one renderer.
- **The spec type is the UNION of the three**, so a spec can hold a
  combination its dialect cannot spell; `check_for` answers which, and
  `translate` refuses rather than approximating.
- **`tmplsub` has no control flow**, which is the line with tera-nv:
  the moment a template needs a condition it needs tera-nv.
- **The substitution does not rescan its own output**, so a
  user-supplied value cannot reach into the context.
- **There is no auto-escaping.** HTML escaping is html-nv's, applied by
  the caller.
- **The argument count is checked before rendering**, and `%n` is
  refused by name — the two bug classes C's printf has.
- **The C length modifiers are parsed and ignored**, because this
  language has one integer width; `has_length_modifier` says when a
  string relied on another.
- **`@tier(embedded)` is claimed for `tmplspec` and `tmplprintf`'s
  integer half**, and `tests/embedded_probe.nv` builds it for a
  Cortex-M4. The three that build lists are not claimed.
- **No reflection**, so a value tree is built by hand; the cost is
  named rather than worked around.
- **One dependency**, numfmt-nv, which is what makes the device claim
  possible.

### Design notes

Why three format languages are one package: they are three syntaxes
over one semantics. `%-08.3f`, `{:<08.3f}` and `{:<08.3}` all say
left-align, zero-fill, at least eight columns, three decimals, fixed
notation. Three parsers and one renderer follow from that, with
`TmplSpec` as the value between them. A program can then read a format
from configuration in whichever dialect its users know, the renderer's
suite is written once, and the twenty edge cases of padding are decided
in one place rather than in three that drift.

Where the line with tera-nv falls: the moment a template needs a
condition it needs tera-nv, and the moment it does not, this is
cheaper to read, cheaper to audit and impossible to make recurse.
Python keeps `string.Template` beside Jinja for the same reason. The
substitution here deliberately does not rescan its own output, which
tera-nv's interface records as a defect in what it graduated from.

Building a `tmplval` tree by hand costs one line per field, and that
cost is named rather than worked around. A run-time walk over a
serialisable value would give the library the fields a sample happened
to populate and silently miss the rest, which is the limit openapi-nv's
interface records for schema derivation.
