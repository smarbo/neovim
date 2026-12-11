# custom kickstart.nvim configuration
includes neotree, bufferline, blink.cmp, and other plugins

## Keybindings

The leader key (`<leader>`) is `Space`.

### General

| Keybind | Action |
| --- | --- |
| `Ctrl + S` | Save and format current file |
| `Space f` | Format current buffer |
| `Esc` | Clear search highlighting |
| `Esc Esc` | Exit terminal mode |
| `Space q` | Open diagnostic location list |
| `Tab` | Accept completion (insert mode) |

### Window Navigation

| Keybind | Action |
| --- | --- |
| `Ctrl + H` | Focus left window |
| `Ctrl + J` | Focus lower window |
| `Ctrl + K` | Focus upper window |
| `Ctrl + L` | Focus right window |

### File Explorer (Neo-tree)

| Keybind | Action |
| --- | --- |
| `Space t n` | Toggle Neo-tree |
| `\` | Reveal current file in Neo-tree |
| `\` (inside Neo-tree) | Close Neo-tree |

### Search (Telescope)

| Keybind | Action |
| --- | --- |
| `Space s f` | Find files |
| `Space s g` | Live grep |
| `Space s w` | Search word under cursor |
| `Space s h` | Search help documentation |
| `Space s k` | Search keybindings |
| `Space s s` | Select Telescope picker |
| `Space s d` | Search diagnostics |
| `Space s r` | Resume previous search |
| `Space s .` | Search recent files |
| `Space s n` | Search Neovim configuration files |
| `Space s /` | Search within open files |
| `Space /` | Fuzzy search current buffer |
| `Space Space` | Find open buffers |

### Language Server (LSP)

| Keybind | Action |
| --- | --- |
| `grn` | Rename symbol |
| `gra` | Execute code action |
| `grr` | Find references |
| `gri` | Go to implementation |
| `grd` | Go to definition |
| `grD` | Go to declaration |
| `grt` | Go to type definition |
| `gO` | Search document symbols |
| `gW` | Search workspace symbols |
| `Space t h` | Toggle inlay hints |

### Git (Gitsigns)

| Keybind | Action |
| --- | --- |
| `]c` | Navigate to next hunk |
| `[c` | Navigate to previous hunk |
| `Space h s` | Stage hunk |
| `Space h r` | Reset hunk |
| `Space h S` | Stage entire buffer |
| `Space h u` | Toggle hunk staging |
| `Space h R` | Reset entire buffer |
| `Space h p` | Preview hunk |
| `Space h b` | Blame current line |
| `Space h d` | Diff against index |
| `Space h D` | Diff against last commit |
| `Space t b` | Toggle current line blame |
| `Space t D` | Preview hunk inline |

### Debugging (DAP)

| Keybind | Action |
| --- | --- |
| `F5` | Start or continue debugging |
| `F1` | Step into |
| `F2` | Step over |
| `F3` | Step out |
| `F7` | Toggle debugger UI |
| `Space b` | Toggle breakpoint |
| `Space B` | Set conditional breakpoint |
