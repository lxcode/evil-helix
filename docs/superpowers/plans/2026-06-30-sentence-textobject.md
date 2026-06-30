# Sentence Text Object Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a Vim-style sentence text object to evil-helix so `dis`/`das`/`cis`/`cas`/`yis`/`yas` (and counted forms) operate on sentences. Visual-mode `vis`/`vas` are out of scope (they route through Helix's native `select_textobject`, not the evil operator-pending callback).

**Architecture:** A pure char-index scanner (`sentence_textobject`) plus a thin dispatcher (`get_sentence_selection`), both in `helix-term/src/commands/evil.rs`, mirroring the existing `get_paragraph_selection`. No `helix-core` changes. Wiring fills the three existing `Sentence` stubs.

**Tech Stack:** Rust, `helix-core` rope primitives (`RopeSlice`, `Range`, `chars_at`, `char`, `len_chars`, `char_to_line`, `line`).

## Global Constraints

- All changes confined to `helix-term/src/commands/evil.rs`. No `helix-core` edits.
- No new keymap or config entries; the operator-pending callback already routes the object char through `TextObject::try_from`.
- Sentence definition is faithful Vim (`:h sentence`): terminator `.`/`!`/`?` + optional run of closers `)`/`]`/`"`/`'`, followed by space/tab/EOL/EOF; blank lines and buffer ends bound a sentence; no abbreviation special-casing.
- `is` excludes trailing whitespace; `as` adds trailing whitespace, or leading whitespace when there is no trailing.
- Cursor on inter-sentence whitespace attaches to the following sentence (documented simplification).
- No emoji, no TODO placeholders in shipped code. Run `cargo fmt -p helix-term` and `cargo clippy --release -p helix-term` before committing.

---

### Task 1: Pure `sentence_textobject` scanner with unit tests

**Files:**
- Modify: `helix-term/src/commands/evil.rs` (add free functions near the other text-object helpers, and a `#[cfg(test)]` module)
- Test: same file, `#[cfg(test)] mod sentence_tests`

**Interfaces:**
- Produces:
  - `fn sentence_textobject(slice: RopeSlice, range: Range, around: bool, count: usize) -> Range`
    (the `around` bool: `false` = inner/`is`, `true` = around/`as`)
- Consumes: `helix_core::{RopeSlice, Range}` (already imported in `evil.rs`).

- [ ] **Step 1: Write the failing tests**

Add at the end of `helix-term/src/commands/evil.rs`:

```rust
#[cfg(test)]
mod sentence_tests {
    use super::sentence_textobject;
    use helix_core::{Range, Rope};

    fn run(text: &str, cursor: usize, around: bool, count: usize) -> (usize, usize) {
        let rope = Rope::from(text);
        let slice = rope.slice(..);
        let r = sentence_textobject(slice, Range::point(cursor), around, count);
        (r.from(), r.to())
    }

    #[test]
    fn inner_basic_first_sentence() {
        // "One two. Three four."  cursor in first sentence
        assert_eq!(run("One two. Three four.", 0, false, 1), (0, 8));
    }

    #[test]
    fn around_adds_trailing_space() {
        assert_eq!(run("One two. Three four.", 0, true, 1), (0, 9));
    }

    #[test]
    fn inner_second_sentence() {
        assert_eq!(run("One two. Three four.", 9, false, 1), (9, 20));
    }

    #[test]
    fn around_last_sentence_takes_leading_space() {
        // No trailing whitespace at EOF -> include the leading space at index 8.
        assert_eq!(run("One two. Three four.", 9, true, 1), (8, 20));
    }

    #[test]
    fn trailing_closer_is_part_of_sentence() {
        // "(See it.) Go."  -> ".)" ends the sentence at index 9
        assert_eq!(run("(See it.) Go.", 1, false, 1), (0, 9));
    }

    #[test]
    fn abbreviation_splits_like_vim() {
        // "e.g. x." -> "e.g." is its own sentence (".'" not followed by ws at index 1)
        assert_eq!(run("e.g. x.", 0, false, 1), (0, 4));
    }

    #[test]
    fn multiple_terminators_treated_as_one_run() {
        // "Really?! Ok."
        assert_eq!(run("Really?! Ok.", 0, false, 1), (0, 8));
    }

    #[test]
    fn paragraph_boundary_inner() {
        // "Hi there.\n\nNext one." cursor at start -> sentence ends before terminator newline
        assert_eq!(run("Hi there.\n\nNext one.", 0, false, 1), (0, 9));
    }

    #[test]
    fn paragraph_boundary_does_not_leak_back() {
        // cursor in second paragraph starts at 'N' (index 11)
        assert_eq!(run("Hi there.\n\nNext one.", 11, false, 1), (11, 20));
    }

    #[test]
    fn count_two_inner() {
        // "A. B. C." count 2 from start -> "A. B." = [0,5)
        assert_eq!(run("A. B. C.", 0, false, 2), (0, 5));
    }

    #[test]
    fn count_two_around() {
        // includes trailing space after "B." -> [0,6)
        assert_eq!(run("A. B. C.", 0, true, 2), (0, 6));
    }

    #[test]
    fn count_past_end_clamps() {
        assert_eq!(run("A. B.", 0, false, 9), (0, 5));
    }
}
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `cargo test -p helix-term sentence_tests 2>&1 | tail -20`
Expected: FAIL — `cannot find function sentence_textobject`.

- [ ] **Step 3: Implement the scanner**

Add near the other text-object helpers in `helix-term/src/commands/evil.rs` (e.g. just above `get_paragraph_selection`):

```rust
fn is_sentence_terminator(c: char) -> bool {
    matches!(c, '.' | '!' | '?')
}

fn is_sentence_closer(c: char) -> bool {
    matches!(c, ')' | ']' | '"' | '\'')
}

fn is_horizontal_space(c: char) -> bool {
    c == ' ' || c == '\t'
}

/// True if the line containing char index `pos` is blank (only a line ending).
fn is_blank_line(slice: RopeSlice, pos: usize) -> bool {
    let line = slice.char_to_line(pos);
    slice
        .line(line)
        .chars()
        .all(|c| c == '\n' || c == '\r')
}

/// Char index one past the content of the sentence beginning at/after `from`.
/// Ends after a terminator-run plus closers that is followed by whitespace,
/// EOL, or EOF; or just before a blank-line paragraph boundary; or at EOF.
fn forward_sentence_end(slice: RopeSlice, from: usize) -> usize {
    let len = slice.len_chars();
    let mut i = from;
    while i < len {
        let c = slice.char(i);
        if is_sentence_terminator(c) {
            let mut end = i + 1;
            while end < len && is_sentence_terminator(slice.char(end)) {
                end += 1;
            }
            while end < len && is_sentence_closer(slice.char(end)) {
                end += 1;
            }
            let boundary = end >= len
                || is_horizontal_space(slice.char(end))
                || matches!(slice.char(end), '\n' | '\r');
            if boundary {
                return end;
            }
            i = end;
            continue;
        }
        if c == '\n' && i + 1 < len && is_blank_line(slice, i + 1) {
            return i;
        }
        i += 1;
    }
    len
}

/// Char index of the first non-whitespace at/after `from`, not crossing a blank line.
fn skip_inter_sentence_space(slice: RopeSlice, from: usize) -> usize {
    let len = slice.len_chars();
    let mut i = from;
    while i < len {
        let c = slice.char(i);
        if is_horizontal_space(c) || c == '\n' || c == '\r' {
            i += 1;
        } else {
            break;
        }
    }
    i
}

/// Start of the paragraph containing `pos`: just after the previous blank line, or BOF.
fn paragraph_start(slice: RopeSlice, pos: usize) -> usize {
    let mut line = slice.char_to_line(pos);
    while line > 0 {
        let prev = line - 1;
        if slice.line(prev).chars().all(|c| c == '\n' || c == '\r') {
            return slice.line_to_char(line);
        }
        line = prev;
    }
    0
}

/// Compute the sentence text object for one cursor.
fn sentence_textobject(slice: RopeSlice, range: Range, around: bool, count: usize) -> Range {
    let len = slice.len_chars();
    if len == 0 {
        return range;
    }
    let pos = range.cursor(slice).min(len.saturating_sub(1));

    // Find the sentence (start, end) containing `pos` by walking from paragraph start.
    let mut start = paragraph_start(slice, pos);
    let mut end = forward_sentence_end(slice, start);
    loop {
        let next = skip_inter_sentence_space(slice, end);
        if pos < next || next >= len || next == end {
            break;
        }
        // Don't cross a blank line into the next paragraph.
        if is_blank_line(slice, next.min(len.saturating_sub(1))) {
            break;
        }
        start = next;
        end = forward_sentence_end(slice, start);
    }

    // Counts: extend the end across (count - 1) further sentences.
    for _ in 1..count {
        let next = skip_inter_sentence_space(slice, end);
        if next >= len || next == end || is_blank_line(slice, next.min(len.saturating_sub(1))) {
            break;
        }
        end = forward_sentence_end(slice, next);
    }

    if !around {
        return Range::new(start, end);
    }

    // Around: trailing horizontal/newline space up to the next sentence; else leading space.
    let trailing = skip_inter_sentence_space(slice, end);
    if trailing > end && !is_blank_line(slice, trailing.min(len.saturating_sub(1))) {
        Range::new(start, trailing)
    } else {
        let mut s = start;
        while s > 0 {
            let c = slice.char(s - 1);
            if is_horizontal_space(c) {
                s -= 1;
            } else {
                break;
            }
        }
        Range::new(s, end)
    }
}
```

- [ ] **Step 4: Run the tests to verify they pass**

Run: `cargo test -p helix-term sentence_tests 2>&1 | tail -20`
Expected: PASS (12 passed). If any case fails, fix the scanner to satisfy the test — the tests are the contract.

- [ ] **Step 5: Lint and commit**

```bash
cd /Users/det/git/evil-helix-wt-sentence
cargo fmt -p helix-term
cargo clippy --release -p helix-term 2>&1 | grep -n "commands/evil.rs" || echo "no clippy warnings in evil.rs"
git add helix-term/src/commands/evil.rs
git commit -m "feat(evil): sentence text object scanner with unit tests"
```

---

### Task 2: Wire the stubs, build, and verify behaviorally

**Files:**
- Modify: `helix-term/src/commands/evil.rs` (enum, `TryFrom<char>`, dispatch, add `get_sentence_selection`)

**Interfaces:**
- Consumes: `sentence_textobject` from Task 1; the existing `EvilContext` (`modifier`, `count`), `Modifier`, and `current!` macro.
- Produces: `fn get_sentence_selection(cx: &mut Context) -> Option<Selection>` and a live `TextObject::Sentence`.

- [ ] **Step 1: Add the `Sentence` enum variant**

In the `TextObject` enum, replace the line `// TODO: Sentence,` with:

```rust
    Sentence,
```

- [ ] **Step 2: Map the `'s'` char**

In `impl TryFrom<char> for TextObject`, replace `// TODO: 's' => Ok(Self::Sentence),` with:

```rust
            's' => Ok(Self::Sentence),
```

- [ ] **Step 3: Add the dispatcher `get_sentence_selection`**

Add immediately after `get_paragraph_selection` in `evil.rs`:

```rust
    fn get_sentence_selection(cx: &mut Context) -> Option<Selection> {
        let (view, doc) = current!(cx.editor);
        let text = doc.text().slice(..);

        let around = match Self::context().modifier.as_ref() {
            Some(m) if m == &Modifier::Inside => false,
            Some(m) if m == &Modifier::Around => true,
            Some(m) => {
                log::error!(
                    "Got an evil text object with an unexpected evil modifier: {:?}",
                    m
                );
                return None;
            }
            None => {
                log::error!("Got an evil text object but no evil modifier");
                return None;
            }
        };

        let count = Self::context().count.unwrap_or(1);

        Some(
            doc.selection(view.id)
                .clone()
                .transform(|range| sentence_textobject(text, range, around, count)),
        )
    }
```

- [ ] **Step 4: Wire the dispatch arm**

In the `match text_object` block (around `evil.rs:273`), replace `// TODO: TextObject::Sentence => todo!(),` with:

```rust
                        TextObject::Sentence => Self::get_sentence_selection(cx),
```

- [ ] **Step 5: Build**

Run: `cd /Users/det/git/evil-helix-wt-sentence && cargo build --release -p helix-term 2>&1 | tail -4`
Expected: `Finished \`release\` profile`, no errors.

- [ ] **Step 6: Behavioral verification (tmux)**

Create `/private/tmp/claude-501/-Users-det-git-evil-helix/8ab21545-c2c3-44a6-9572-0a01a1289e90/scratchpad/sent.md`:

```
One two. Three four.

A short one. Another here. Last bit.
```

Drive the built binary `target/release/hx` at a normal width with `soft-wrap.enable = true` off (use `-c` minimal config with `right=["position"]`), and verify, capturing the buffer after each:

- Cursor at `1:1`, `das` deletes `One two. ` leaving `Three four.` on line 1.
- Cursor at `1:1`, `dis` deletes `One two.` leaving ` Three four.`.
- Cursor in "Another here." then `cis` enters insert with that sentence removed.
- Cursor at start of line 3, `d2as` deletes `A short one. Another here. `.
- `yas` yanks the sentence plus its trailing space (paste with `p` to confirm).

Record observed before/after for each in the commit message body or task notes.

- [ ] **Step 7: Lint and commit**

```bash
cd /Users/det/git/evil-helix-wt-sentence
cargo fmt -p helix-term
cargo clippy --release -p helix-term 2>&1 | grep -n "commands/evil.rs" || echo "no clippy warnings in evil.rs"
git add helix-term/src/commands/evil.rs
git commit -m "feat(evil): wire sentence text object (dis/das/cis/cas/yis/yas)"
```

---

## Post-implementation (outside the task loop)

- Spawn a code-review workflow on the branch diff; address findings until it approves.
- Decide with the user whether to cherry-pick onto `all-fixes` (for the friend) and/or rebuild/install across machines, and whether to open an upstream-evil PR.
