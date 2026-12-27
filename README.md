# rope-blood

Zero-capability, pure-Blood B-tree UTF-8 rope (inspired by [Ropey](https://github.com/cessen/ropey) and Zed's `SumTree`).

## Features

- **Shallow B-tree of UTF-8 chunks** (512–1024 B leaves, up to 16 children per internal node — height ≤ 4 even for 100 MB documents).
- **O(1) document metrics & O(log N) coordinate conversions** across UTF-8 bytes, Unicode scalar chars, lines (`\n`), and UTF-16 code units (LSP-ready).
- **O(N) bottom-up bulk construction** (`Rope.from_str`) with newline-aware chunk splitting.
- **O(log N) editing** (`insert`, `remove`, `replace`) with automatic B-tree splitting and rebalancing.
- **Zero-copy chunk access** (`chunk_at_byte`) for streaming text directly into tree-sitter's `TSInput.read` callback or renderers.

## Usage

```blood
Package {
    name: "my_editor"
    version: "0.1.0"
    deps: [
        Dep { name: "rope", source: .Git { url: "https://github.com/uhvesta/rope-blood.git", rev: "<rev>" } }
    ]
}
```
