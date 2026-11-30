---
sidebar_position: 10
---

# IDE support

Spinach ships a language server (`spinachlang-lsp`, installed with
`pip install spinachlang`) that speaks the standard Language Server Protocol
over stdio. On top of it, the [`spinachlang-lsp`](https://github.com/spinachlang/spinachlang-lsp)
repo provides ready-made editor extensions.

## What you get in any editor

- **Diagnostics** as you type: syntax errors with exact line/column (from the
  Rust parser), semantic errors (unknown gate, undeclared name, bad import)
  underlined at the offending name.
- **Completion**: all gates with signatures, keywords, your declared qubits /
  bits / lists / pipelines, importable modules after `import` / `from`, and
  the exported names of a module after `from thatmodule import`.
- **Hover**: gate reference documentation; for your own names, the declaration.
- **Go-to-definition**: on a declared name jumps to its declaration; on an
  imported name (e.g. `bell` from `from bell import bell`) jumps into the
  module file, e.g. `spinachlang/stdlib/bell.sph`; `module.attr` works too.
- **Find references** and **rename** across the file.
- **Outline** (document symbols): the list of declarations in the file.

## VS Code

Install the **SpinachLang** extension from the
[`spinachlang-lsp`](https://github.com/spinachlang/spinachlang-lsp) repo
(a `.vsix` is attached to each release; or build it with `npm install && npm run package`
and use `Extensions: Install from VSIX...`). It registers `.sph` files, adds
syntax highlighting, and starts the server automatically. If `spinachlang-lsp`
is not on your `PATH`:

```json
"spinachlang.serverPath": "/path/to/spinachlang-lsp"
```

## Neovim

```lua
vim.filetype.add({ extension = { sph = "spinach" } })

require("lspconfig.configs").spinachlang = {
  default_config = {
    cmd = { "spinachlang-lsp" },
    filetypes = { "spinach" },
    root_dir = function(fname)
      return vim.fs.root(fname, { ".git", "*.sph" }) or vim.fn.getcwd()
    end,
  },
}
require("lspconfig").spinachlang.setup({})
```

Without lspconfig, use `vim.lsp.start({ name = "spinachlang", cmd = { "spinachlang-lsp" }, root_dir = ... })`
in a `FileType` autocmd. Full snippets: [neovim/README.md](https://github.com/spinachlang/spinachlang-lsp/blob/main/neovim/README.md).

## Other editors

Any LSP-capable editor works with the same `spinachlang-lsp` command — Helix,
Emacs (lsp-mode), JetBrains (LSP4IJ plugin), Sublime Text (LSP package), Kate,
Vim (vim-lsp), coc.nvim. Copy-paste snippets for each:
[other-editors.md](https://github.com/spinachlang/spinachlang-lsp/blob/main/other-editors.md).

## Running the server manually

```bash
spinachlang-lsp                 # stdio (what editors use)
spinachlang-lsp --tcp --port 2087   # TCP, for debugging
```
