# Configuration
GUI specific configuration can be placed at `ginit.vim` file. Usually at `~/.config/nvim/ginit.vim` path.
In this file it is possible to set nvim-gtk specific settings by check `g:GtkGuiLoaded` variable.
```vimscript
if exists('g:GtkGuiLoaded')
  " some code here
endif
```
# Font settings
By default gnome settings are used:
```
gsettings get org.gnome.desktop.interface monospace-font-name
```

Also it is possible to set font use next command:
```
call rpcnotify(1, 'Gui', 'Font', 'DejaVu Sans Mono 12')
```

Or just use neovim-qt config commands:
```
GuiFont <font-name>:h14
```

neovim-qt api support limited to only font settings.

# Commands
There is NeoVIM plugin to support neovim-gtk commands. This plugin by default installed at `$(PREFIX)/share/nvim-gtk/runtime` and automatically loaded at startup. But this path can be overwritten by setting environment variable `NVIM_GTK_RUNTIME_PATH`.