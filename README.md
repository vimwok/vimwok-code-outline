# vimwok-code-outline

A code outline and a picker for document symbols.

```lua
require("nvim_code_outline").setup()
```

Setup uses Aerial. The separate `nvim_code_outline.inspector` module uses vimwok-editor-core, an attached language server and Telescope.

<!-- package-keys -->
## Developer profile shortcuts

`<leader>` is Space.

| Key | Mode | Action |
| --- | --- | --- |
| `<leader>cs` | n | Document symbols |
| `<leader>cS` | n | Grouped document symbols |
| `<leader>co` | n | Toggle code outline |
| `<leader>cO` | n | Outline navigation |
| `<F7>` | n | Document symbols |

#### Outline navigation (Space cO)

| Key | Mode | Action |
| --- | --- | --- |
| `h / l` | n | Go to the parent / child symbol |
| `<CR> / <2-LeftMouse>` | n | Jump to the selected symbol |
| `<C-v> / <C-s>` | n | Open the symbol in a vertical / horizontal split |
| `q / <Esc> / <C-c>` | n | Close outline navigation |

#### Code outline (Aerial / Space co)

| Key | Mode | Action |
| --- | --- | --- |
| `? / g?` | n | Show all active outline mappings |
| `<CR> / <2-LeftMouse>` | n | Jump to the selected symbol |
| `<C-v> / <C-s>` | n | Jump to symbol in a vertical / horizontal split |
| `p` | n | Preview the symbol in the source window |
| `<C-j> / <C-k>` | n | Next / previous symbol and preview it |
| `{ / }` | n | Previous / next symbol |
| `[[ / ]]` | n | Previous / next symbol at a higher level |
| `o / za` | n | Toggle symbol subtree |
| `O / zA` | n | Toggle symbol subtree recursively |
| `l / zo` | n | Expand symbol subtree |
| `L / zO` | n | Expand symbol subtree recursively |
| `h / zc` | n | Collapse symbol subtree |
| `H / zC` | n | Collapse symbol subtree recursively |
| `zr / zm` | n | Increase / decrease outline expansion depth |
| `zR / zM` | n | Expand / collapse all outline symbols |
| `q` | n | Close the code outline |
<!-- /package-keys -->
