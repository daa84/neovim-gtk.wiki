# Configuration
GUI specific configuration can be placed at `ginit.vim` file. Usually at `~/.config/nvim/ginit.vim` path.
In this file it is possible to set nvim-gtk specific settings by check `g:GtkGuiLoaded` variable.
```vim
if exists('g:GtkGuiLoaded')
  " some code here
endif
```
# Font settings
By default gnome settings are used:
```bash
gsettings get org.gnome.desktop.interface monospace-font-name
```

Also it is possible to set font use next command:
```vim
call rpcnotify(1, 'Gui', 'Font', 'DejaVu Sans Mono 12')
```

Or just use neovim-qt config commands:
```vim
GuiFont Font Name:h14
```

neovim-qt api support limited to only font settings.

# Ligatures
No need to any addition configuration for ligature support, just use special font (e.g. [Fira Code](https://github.com/tonsky/FiraCode))

# Options
To enable external autocompletion popup menu (this function limited a bit, so disabled by default)
```vim
call rpcnotify(1, 'Gui', 'Option', 'Popupmenu', 1)
```
To disable external tabline (enabled by default)
```vim
call rpcnotify(1, 'Gui', 'Option', 'Tabline', 0)
```
`NVIM_GTK_NO_HEADERBAR=1` environment variable hides 'headerbar' bar.

# Runtime
There is NeoVIM plugin to support neovim-gtk commands. This plugin by default installed at `$(PREFIX)/share/nvim-gtk/runtime` and automatically loaded at startup. But this path can be overwritten by setting environment variable `NVIM_GTK_RUNTIME_PATH`.