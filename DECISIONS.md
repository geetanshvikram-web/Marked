# Design Decisions

This document outlines 10 non-trivial architectural divergences and design decisions made during the port of `marked.js` to `marked-rs`, explaining the rationale behind each choice.

## 1. Zero External Markdown Crates
**Decision:** We avoided utilizing existing Rust markdown engines (like `pulldown-cmark` or `markdown`) and built the AST and tokenizer entirely from scratch using only the standard library and the `regex` crate.
**Rationale:** The goal of the hackathon was to faithfully port a specific JavaScript library's quirks and exact behavior. Existing crates implement the CommonMark spec natively, which would fail differential fuzzing against `marked.js` due to `marked`'s unique historical design choices.

## 2. Emulating `node/marked` Tokenization (Two-Pass Architecture)
**Decision:** We maintained a strict two-pass architecture: a Block Lexer followed by an Inline Parser.
**Rationale:** While single-pass parsers are faster, `marked.js` handles block-level structures (lists, blockquotes) first before resolving inline elements (links, emphasis). We kept this architecture because inline token resolution often depends on block boundaries and link reference definitions collected during the block phase.

## 3. Hand-rolled Delimiter Stack for Emphasis
**Decision:** We discarded `marked.js`'s monolithic regexes for emphasis (`*`, `_`, `**`, `__`) and implemented a manual delimiter stack algorithm.
**Rationale:** The JS regexes fail catastrophically on deeply nested or intertwined formatting (e.g., `***foo** bar*`). By using a delimiter stack (inspired by CommonMark Rule 9), we dramatically increased spec compliance without sacrificing the specific outputs that `marked.js` expects.

## 4. `OnceLock` for Static Regex Compilation
**Decision:** We utilized `std::sync::OnceLock` (stable 1.70+) to globally cache compiled regular expressions.
**Rationale:** `marked.js` creates and executes regexes dynamically. In Rust, compiling a regex is computationally expensive. By caching them statically, we achieve zero-cost compilation on subsequent parses, significantly contributing to our 2.4x - 6.6x performance improvement over the JS original.

## 5. Strict HTML and URL Escaping
**Decision:** We completely rewrote the URL and email encoding logic (`encode_email` and `encode_href`) to iterate character-by-character.
**Rationale:** The original JS library relies on `decodeURIComponent` and browser-centric heuristics. These APIs do not map 1:1 to Rust's standard library. Implementing a strict, hand-rolled percent-encoder ensured we survived differential fuzzing against the original while avoiding unhandled panics.

## 6. Regex Complexity and DOS Prevention (Label Parsing)
**Decision:** We abandoned regex for parsing link labels (`[label]: url`) and replaced it with a manual bracket-counting state machine with a strict 999-character limit.
**Rationale:** The `marked.js` regex exhibits catastrophic backtracking and O(N²) behavior on deeply nested brackets or massively long unclosed labels. The manual state machine eliminates this Denial of Service vector while strictly adhering to the CommonMark specification limit.

## 7. Exact Checkbox Serialization Ordering
**Decision:** We hardcoded the HTML rendering of task list checkboxes to strictly output `<input disabled="" type="checkbox" checked="">`.
**Rationale:** Idiomatic Rust/HTML engines typically order attributes alphabetically or logically. However, differential fuzzing demands byte-for-byte equivalence. Emulating the exact attribute output order of the original JS engine was necessary to survive 60 seconds of continuous fuzzing with zero divergences.

## 8. Explicit State Tracking for List Items
**Decision:** We added explicit `line_idx` and `indent` whitespace tracking fields to the Block Lexer.
**Rationale:** `marked.js` uses loose regex heuristics to determine if a string continues a list item. In Rust, tracking the exact character indentation and line numbers prevents edge cases where un-indented paragraphs were incorrectly swallowed by preceding lists.

## 9. Chunked Streaming API (`parse_stream`)
**Decision:** We implemented a `parse_stream` API that accepts an `IntoIterator<Item = AsRef<str>>` rather than just a monolithic string slice.
**Rationale:** `marked.js` cannot stream because its regex-heavy core requires the entire file in memory. We introduced this streaming frontend in Rust to accommodate modern use cases (like processing chunked network responses) while internally buffering to satisfy the block lexer, offering a capability the original library lacks.

## 10. Owned Strings (AST) vs Zero-Copy Slices
**Decision:** We explicitly chose to use owned `String` types for most of the `Token` AST rather than zero-copy `&'a str` references.
**Rationale:** While zero-copy parsing is idiomatic in Rust for maximum performance, `marked.js` relies heavily on mutating text during the inline parsing phase (e.g., smartypants typographical substitutions and HTML entity escaping). An owned string AST allowed us to faithfully reproduce these mutations without fighting the borrow checker, representing the optimal trade-off between implementation time and behavioral equivalence.
