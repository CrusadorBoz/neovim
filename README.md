# neovim
# Neovim Setup Instructions

This guide reproduces the configuration in `neovim-main.zip`. It's a minimal `lazy.nvim`-based setup with Tokyo Night, lualine, and Telescope. Should feel familiar coming from a clean Django/Nginx project layout — clear separation of concerns, one job per file.

## What you're building

```
~/.config/nvim/
├── init.lua                    -- entry point, requires the three configs below
├── lazy-lock.json              -- generated, pins plugin commits
├── lazyvim.json                -- generated, lazy.nvim state
└── lua/
    ├── config/
    │   ├── options.lua         -- vim.opt settings (line numbers, indent, etc.)
    │   ├── keybinds.lua        -- leader key + global keymaps
    │   └── lazy.lua            -- bootstraps lazy.nvim, loads plugins/
    └── plugins/
        ├── colorscheme.lua     -- tokyonight + lualine
        └── telescope.lua       -- telescope + plenary
```

Plugins included: `lazy.nvim`, `tokyonight.nvim`, `lualine.nvim`, `nvim-web-devicons`, `telescope.nvim` (tag 0.1.8), `plenary.nvim`.

## Prerequisites

You'll need Neovim 0.9+ (0.10+ preferred — `vim.uv` in `lazy.lua` is the modern API), `git`, `ripgrep` for Telescope's live grep, and a Nerd Font in your terminal so lualine and `nvim-web-devicons` render the glyphs correctly.

On Ubuntu/Debian (your VPS or local):

```bash
sudo apt update
sudo apt install neovim git ripgrep
```

If your distro's `neovim` package is older than 0.9, use the official PPA or grab the AppImage from the Neovim GitHub releases — Ubuntu LTS repos lag significantly. For the Nerd Font, JetBrainsMono Nerd Font is a solid pick (matches the JetBrains Mono you already use on bozcode.com); install it locally and set it as your terminal font.

## Step 1: Back up any existing config

If `~/.config/nvim` already exists, move it aside:

```bash
mv ~/.config/nvim ~/.config/nvim.bak 2>/dev/null
mv ~/.local/share/nvim ~/.local/share/nvim.bak 2>/dev/null
mv ~/.local/state/nvim ~/.local/state/nvim.bak 2>/dev/null
mv ~/.cache/nvim ~/.cache/nvim.bak 2>/dev/null
```

The `share`, `state`, and `cache` dirs hold plugin installs and runtime data — wiping them with the config gives you a clean first run.

## Step 2: Create the directory structure

```bash
mkdir -p ~/.config/nvim/lua/config
mkdir -p ~/.config/nvim/lua/plugins
cd ~/.config/nvim
```

## Step 3: Create `init.lua`

This is the entry point. Three lines, loads the three config modules in order:

```lua
require('config.options')
require('config.keybinds')
require('config.lazy')
```

```bash
cat > ~/.config/nvim/init.lua <<'EOF'
require('config.options')
require('config.keybinds')
require('config.lazy')
EOF
```

## Step 4: Create `lua/config/options.lua`

Editor options — line numbers, relative numbers, cursor line highlight, 4-space shift width:

```lua
vim.opt.number = true
vim.opt.cursorline = true
vim.opt.relativenumber = true
vim.opt.shiftwidth = 4
```

## Step 5: Create `lua/config/keybinds.lua`

Sets `<Space>` as the leader key and maps `<leader>z` to open the netrw file explorer (`:Ex`):

```lua
vim.g.mapleader = " "
vim.keymap.set("n", "<leader>z", vim.cmd.Ex)
```

The leader being set in this file specifically — before `lazy.lua` runs — matters. Plugins that map leader keybinds need `mapleader` already defined when they load, otherwise they pick up the default `\`.

## Step 6: Create `lua/config/lazy.lua`

This bootstraps the `lazy.nvim` plugin manager. On first launch, if `lazy.nvim` isn't already in `stdpath("data")/lazy/lazy.nvim`, it git-clones it. Then it prepends that path to the runtime path and calls `lazy.setup` with `{ import = "plugins" }`, which auto-imports every file in `lua/plugins/`:

```lua
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not (vim.uv or vim.loop).fs_stat(lazypath) then
  local lazyrepo = "https://github.com/folke/lazy.nvim.git"
  local out = vim.fn.system({ "git", "clone", "--filter=blob:none", "--branch=stable", lazyrepo, lazypath })
  if vim.v.shell_error ~= 0 then
    vim.api.nvim_echo({
      { "Failed to clone lazy.nvim:\n", "ErrorMsg" },
      { out, "WarningMsg" },
      { "\nPress any key to exit..." },
    }, true, {})
    vim.fn.getchar()
    os.exit(1)
  end
end
vim.opt.rtp:prepend(lazypath)

require("lazy").setup({
  spec = {
      -- import your plugins
      { import = "plugins" },
  },
  change_detection = { notify = false }
})
```

The `change_detection = { notify = false }` line silences the popup that otherwise nags you every time you save a config file.

## Step 7: Create `lua/plugins/colorscheme.lua`

Tokyo Night colorscheme + lualine status bar themed to match. The `enable_transparency` function is defined but commented out — uncomment the call inside the config function if you want a transparent background (handy if your terminal has a blurred backdrop you actually want to see):

```lua
local function enable_transparency()
    vim.api.nvim_set_hl(0, "Normal", { bg = "none" })
end

return {
    {
        "folke/tokyonight.nvim",
        config = function()
            vim.cmd.colorscheme "tokyonight"
            -- enable_transparency()
        end
    },
    {
        "nvim-lualine/lualine.nvim",
        dependencies = {
            "nvim-tree/nvim-web-devicons",
        },
        opts = {
            theme = 'tokyonight',
        }
    },
}
```

## Step 8: Create `lua/plugins/telescope.lua`

Telescope (fuzzy finder) pinned to tag `0.1.8`, with `plenary.nvim` as its required dependency. Sets up four leader keybinds: `<leader>ff` find files, `<leader>fg` live grep, `<leader>fb` buffers, `<leader>fh` help tags:

```lua
return {
    'nvim-telescope/telescope.nvim', tag = '0.1.8',
    dependencies = { 'nvim-lua/plenary.nvim' },
    config = function()
        local builtin = require('telescope.builtin')
        vim.keymap.set('n', '<leader>ff', builtin.find_files, { desc = 'Telescope find files' })
        vim.keymap.set('n', '<leader>fg', builtin.live_grep, { desc = 'Telescope live grep' })
        vim.keymap.set('n', '<leader>fb', builtin.buffers, { desc = 'Telescope buffers' })
        vim.keymap.set('n', '<leader>fh', builtin.help_tags, { desc = 'Telescope help tags' })
    end
}
```

`live_grep` is what needs `ripgrep` on the system. Without it that one keybind silently turns up nothing.

## Step 9: First launch

```bash
nvim
```

On first run, `lazy.nvim` clones itself, then immediately starts cloning the rest of the plugins. You'll see the lazy UI pop up showing install progress. Wait for it to finish — usually 10–20 seconds depending on network — then quit (`:q`) and reopen. Tokyo Night should be applied and lualine should be at the bottom of the screen.

If you want to pin to the exact same plugin commits as the original config, drop the `lazy-lock.json` from the zip into `~/.config/nvim/lazy-lock.json` *before* the first launch. Then run `:Lazy restore` inside Neovim and it'll check out those specific commits instead of latest.

## Verifying it works

Inside Neovim:

- `:Lazy` — opens the plugin manager UI; everything should be green/installed.
- `:checkhealth` — surfaces missing dependencies (ripgrep, Nerd Font, etc.).
- `<Space>ff` — should open the Telescope file picker.
- `<Space>fg` — live grep across the cwd (this is the one that needs ripgrep).
- `<Space>z` — opens netrw in the current file's directory.

## The keymap reference for daily use

| Key | Action |
|---|---|
| `<Space>` | Leader key |
| `<leader>z` | Open netrw file explorer |
| `<leader>ff` | Telescope: find files |
| `<leader>fg` | Telescope: live grep |
| `<leader>fb` | Telescope: list open buffers |
| `<leader>fh` | Telescope: search help tags |

## Adding to it later

The structure makes extending easy. To add a plugin, drop a new file in `~/.config/nvim/lua/plugins/` returning a lazy.nvim spec table — for example `~/.config/nvim/lua/plugins/treesitter.lua` returning `{ "nvim-treesitter/nvim-treesitter", ... }`. The `{ import = "plugins" }` line in `lazy.lua` picks it up automatically on next launch, and `:Lazy sync` installs it.

For your Django/PHP work specifically, the natural next additions would be `nvim-treesitter` (better syntax highlighting for Python, PHP, JS, Lua), `nvim-lspconfig` + `mason.nvim` for LSP (pyright/pylsp for Django, intelephense for PHP), and `nvim-cmp` for completion. The current config is a starting point, not a finished IDE setup.

## VPS-specific note

If you're putting this on the bozcode.com VPS — given your existing RAM pressure from VS Code Remote SSH — Neovim is dramatically lighter. A typical Neovim session with this config sits around 50–80 MB resident vs. the ~5.5 GB you saw from the Remote SSH extension host and Pylance. If you ever want a lower-footprint editing path over Tailscale SSH, this is it.
