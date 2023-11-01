Keybindings preset for VS Code terminal differs from default keybindings due to VS Code terminal substituting some key combinations and having default shortcuts for others.

Following defaults to Colemak layout, but qwerty variant is usually present too if it is important.

```toml
[keybindings.editor]
EditorPaste = [
    { modifiers = "Ctrl", key = { type = "Char", args = "u"  } },
]

# VSCode terminal maps Ctrl+Backspace to Ctrl + w
EditorDeleteWord = [
    { modifiers = "Ctrl", key = { type = "Char", args = "w"  } },
]

# VSCode terminal maps Ctrl+Delete to Alt + d
EditorDeleteNextWord = [
    { modifiers = "Alt", key = { type = "Char", args = "d"  } },
]

EditorNextTab = [
    # { modifiers = "Alt", key = { type = "Char", args = "l" } }, # for Qwerty
    { modifiers = "Alt", key = { type = "Char", args = "i" } }, # for Colemak
]

EditorPrevTab = [
    # { modifiers = "Alt", key = { type = "Char", args = "j" } }, # for Qwerty
    { modifiers = "Alt", key = { type = "Char", args = "n" } }, # for Colemak
]

EditorCloseTab = [
    { modifiers = "Alt", key = { type = "Char", args = "f" } },
]

# Vs Code sends Ctrl+Space as Ctrl+Shift+2
EditorTryExpand = [
    { modifiers = "Ctrl+Shift", key = { type = "Char", args = "2" } },
]

# Vs Code sends Ctrl+/ as Ctrl+Shift+2
EditorToggleComment = [
    { modifiers = "Ctrl+Shift", key = { type = "Char", args = "-" } },
]


```