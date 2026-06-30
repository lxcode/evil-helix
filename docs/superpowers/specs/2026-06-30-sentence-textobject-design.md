# Sentence text object for evil-helix


<!-- toc -->

## Contents

- [Summary](#summary)
- [Scope](#scope)
- [Definition of a sentence (faithful Vim)](#definition-of-a-sentence-faithful-vim)
- [Behavior](#behavior)
- [Architecture](#architecture)
  - [Wiring (existing stubs)](#wiring-existing-stubs)
- [Edge cases to handle](#edge-cases-to-handle)
- [Testing](#testing)
- [Out of scope / future](#out-of-scope--future)

<!-- tocstop -->

## Summary

Add a Vim-style sentence text object to evil-helix so the operator-pending
commands work with sentences: `dis`/`das`, `cis`/`cas`, `yis`/`yas`
(and counted forms such as `d2as`). Upstream Helix has no sentence text object
([helix-editor/helix#6741](https://github.com/helix-editor/helix/issues/6741)),
and the evil fork already left stubs for it. This fills those stubs.

## Scope

- Evil-only and isolated: all changes live in
  `helix-term/src/commands/evil.rs`. No changes to `helix-core`, so the feature
  does not increase upstream rebase-conflict surface, consistent with the fork's
  isolation philosophy.
- Not in scope: native Helix `mi s` / `ma s` (would require a
  `select_textobject` arm); **visual-mode `vis` / `vas`**; sentence *motions*
  (`)` / `(`). Those can be separate follow-ups. Visual-mode `i`/`a` route
  through Helix's native `select_textobject`, not the evil operator-pending
  callback, so `vis`/`vas` cannot be delivered without adding an `'s'` arm there
  (which would also yield native `mi s`/`ma s`) or rebinding `i`/`a` in evil
  select mode. Both fall outside the isolated, evil.rs-only scope chosen here.

## Definition of a sentence (faithful Vim)

Matches Vim's `:h sentence`:

- A sentence ends at `.`, `!`, or `?`, optionally followed by any run of the
  closing characters `)`, `]`, `"`, `'`, when that is followed by a space, a
  tab, or the end of a line.
- A blank line (paragraph boundary) is also a sentence boundary, as are the
  start and end of the buffer.
- No special handling of abbreviations: `e.g. ` ends a sentence, exactly as in
  Vim.

## Behavior

For the range's cursor position:

1. **Start**: scan backward to just past the previous sentence terminator
   (its trailing closers and the whitespace that follows it), stopping at a
   paragraph boundary or the start of the buffer.
2. **End**: scan forward to the next terminator and its trailing closers, or to
   a paragraph boundary or the end of the buffer.

Modifier semantics:

| Modifier      | Selection                                                                 |
|---------------|---------------------------------------------------------------------------|
| `is` (inner)  | sentence start through the terminator/closers, excluding trailing whitespace |
| `as` (around) | as inner, plus the trailing whitespace run up to the next sentence        |

`as` Vim rule: when there is no trailing whitespace (the sentence ends the
paragraph or buffer), include the *leading* whitespace before the sentence
instead.

`count` (e.g. `d2as`): extend the end across N sentences; for `as` the trailing
(or leading) whitespace of the final sentence is included. Applied per range, so
multi-cursor selections behave like the other evil text objects.

## Architecture

One pure helper plus one thin dispatcher, both in `evil.rs`:

```rust
/// Pure: compute the sentence range for a single cursor. No editor state.
/// `around` = false for `is` (inner), true for `as` (around).
fn sentence_textobject(
    slice: RopeSlice,
    range: Range,
    around: bool,
    count: usize,
) -> Range;

/// Thin: mirror get_paragraph_selection — map the evil modifier
/// (Inside -> around=false, Around -> around=true), read the count, and
/// transform each range in the current selection.
fn get_sentence_selection(cx: &mut Context) -> Option<Selection>;
```

`sentence_textobject` is written against `RopeSlice` and public `helix-core`
primitives (`char_to_line`, `line_to_char`, grapheme boundaries, char
iteration), so it is unit-testable without an editor and does not depend on
`helix-core` internals.

### Wiring (existing stubs)

- `TextObject` enum: replace `// TODO: Sentence,` with `Sentence`.
- `TryFrom<char>`: replace `// TODO: 's' => Ok(Self::Sentence),` with the live
  arm.
- Dispatch (around `evil.rs:273`): replace
  `// TODO: TextObject::Sentence => todo!(),` with
  `TextObject::Sentence => Self::get_sentence_selection(cx),`.

No keymap change: the operator-pending key callback already reads an arbitrary
object char and routes it through `TextObject::try_from`, so `dis` works once
`'s'` maps. No config change: the path is only reachable in evil mode.

## Edge cases to handle

- Cursor on the whitespace between two sentences: treat that whitespace as part
  of the following sentence. This is one deliberate simplification of strict Vim,
  which treats an inter-sentence whitespace run as its own inner object; revisit
  only if it feels wrong in practice.
- Cursor on a blank line between paragraphs.
- Terminator at end of line with no trailing space (newline counts as the
  boundary).
- Trailing closers: `(See foo.)` — the `.)` ends the sentence.
- Multiple terminators: `Really?!` — treated as a single terminator run.
- First/last sentence of the buffer (no preceding/following boundary).
- Count that runs past the last sentence: clamp to buffer end.

## Testing

- **Unit tests** (`#[cfg(test)]`, standard Rust `#[test]`, as in
  `helix-core/src/textobject.rs`) for `sentence_textobject`: each edge case
  above, both `is` and `as`, and counts. Pure function, so tests need no editor.
- **Behavioral (tmux)**: drive the installed binary on a prose buffer and assert
  the resulting selection/edit for `dis`, `das`, `cis`, `yas`, counted forms,
  and across blank lines — the same harness used for the cursor fixes.

## Out of scope / future

- Native `mi s` / `ma s` (helix-core `textobject_sentence`).
- Sentence motions `)` / `(`.
- Configurable terminator set or abbreviation awareness.
