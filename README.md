# markdown2mm

[English](README.md) | [中文](README-CN.md)

A Python tool to convert Markdown files to Freeplane mind map format (.mm).

## Features

- Convert Markdown hierarchical structure to Freeplane mind map
- Fully compatible with Freeplane (no "unknown software" warning)
- Simple and fast, single file dependency
- Supports automatic batch conversion

## Markdown Format

The converter supports the following Markdown structure:

```markdown
# Root Node Title

## Branch 1

- Sub-node 1.1
- Sub-node 1.2
  - Child node 1.2.1

## Branch 2

- Sub-node 2.1
- Sub-node 2.2
```

### Rules

| Markdown | Mind Map Level |
|----------|----------------|
| `#` | Root node |
| `##` | Main branch |
| `- ` (no indent) | Sub-branch |
| `  - ` (2 spaces) | Child node |
| `    - ` (4 spaces) | Grandchild node |
| ... | Supports unlimited depth |

## Installation

No additional dependencies required. Just Python 3.6+.

```bash
git clone https://github.com/yangzhiyao/markdown2mm.git
cd markdown2mm
```

## Usage

### Auto-convert

Place your `.md` file in the same directory as `md2mm.py`, then run:

```bash
python md2mm.py
```

The tool will automatically find and convert the first `.md` file.

### Specify file

```bash
python md2mm.py "your_document.md"
```

The output `.mm` file will be generated in the same directory.

### Example

Input `example.md`:

```markdown
# Project Planning

## Phase 1

- Requirements analysis
- Design review
  - UI design
  - Architecture design

## Phase 2

- Development
- Testing
```

Run:

```bash
python md2mm.py example.md
```

Output: `example.mm` (can be opened directly in Freeplane)

## License

MIT
