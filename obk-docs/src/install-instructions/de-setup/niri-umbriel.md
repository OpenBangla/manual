# Niri and Umbriel

This guide explains how to use OpenBangla Keyboard in the Niri and Umbriel Wayland compositors. OpenBangla is an **IBus engine**: IBus connects an input method to applications, while OpenBangla handles Bangla layouts such as Avro Phonetic. You need both IBus and OpenBangla installed.

Install OpenBangla first by following the [installation instructions](../install-instructions.md). Make sure IBus is installed too. On Fedora, for example:

```sh
sudo dnf install ibus ibus-gtk3
```

## Add OpenBangla to IBus

After installing OpenBangla, log out and back in so IBus can discover its engine. Open IBus Preferences:

```sh
ibus-setup
```

In **Input Method**, click **Add**, find **Bengali**, choose **OpenBangla Keyboard**, and confirm. If the engine is already listed, no change is needed. OpenBangla uses **Avro Phonetic** by default. Open the OpenBangla Keyboard application to change the layout or its preferences.

Check that the engine is registered:

```sh
ibus list-engine | grep -i OpenBangla
```

## Start IBus in the compositor session

IBus 1.5.32 and newer supports the Wayland input-method-v2 protocol. Start its Wayland frontend with:

```sh
ibus start --type wayland
```

### Niri

The IBus project documents an XDG autostart entry for Niri. Create `~/.config/autostart/org.freedesktop.IBus.Panel.Wayland.Gtk3.desktop`:

```ini
[Desktop Entry]
Name=IBus Wayland
Exec=ibus start --type wayland
Type=Application
Icon=ibus
NoDisplay=true
OnlyShowIn=niri;
```

The Niri IBus guide notes that starting IBus directly with Niri's `spawn-at-startup` may not work. See the [IBus Niri setup](https://github.com/ibus/ibus/wiki/WaylandDesktop#niri-desktop-environment) for details.

### Umbriel

Umbriel can start IBus from its own session autostart list. Edit `~/.config/umbriel/config.toml`, keeping any commands already in the list, and add `ibus start --type wayland`:

```toml
[general]
autostart = ["noctalia", "ibus start --type wayland"]
```

Restart the Umbriel session after changing its autostart list.

## Select OpenBangla and type

You can select OpenBangla from IBus's input-method menu, or run:

```sh
ibus engine OpenBangla
```

To return to English (US):

```sh
ibus engine xkb:us::eng
```

Open a text field, type `ami`, then press **Space** to commit `আমি`. IBus may have a default input-method shortcut, but it can conflict with compositor shortcuts. You can bind a direct toggle in the compositor instead.

For Niri, add this inside the `binds` block of `~/.config/niri/config.kdl` (or an included keybinds file):

```kdl
SUPER+SHIFT+SPACE repeat=false { spawn-sh "if [ \"$(ibus engine)\" = OpenBangla ]; then ibus engine xkb:us::eng; else ibus engine OpenBangla; fi"; }
```

For Umbriel, add this under `[keybinds]` in `~/.config/umbriel/config.toml`:

```toml
"Super+Shift+Space" = { action = 'spawn if [ "$(/usr/bin/ibus engine)" = OpenBangla ]; then /usr/bin/ibus engine xkb:us::eng; else /usr/bin/ibus engine OpenBangla; fi', repeat = false }
```

These examples use **Super+Shift+Space**. Pick another shortcut if it is already used by your compositor or applications.

## Keep the suggestion window from taking focus

If the candidate window appears but typing stops, the compositor may be focusing IBus's suggestion window. The GTK frontend usually has the app ID `ibus-ui-gtk3`. Tell the compositor to float it without focusing it.

For Niri, add a window rule:

```kdl
window-rule {
    match app-id="^ibus-ui-gtk3$"
    open-floating true
    open-focused false
}
```

For Umbriel, add:

```toml
[[window_rule]]
match.app_id = "^ibus-ui-gtk3$"
default_floating = true
default_focused = false
```

If the rule does not match, inspect the actual app ID with `niri msg windows` or `umbriel windows` and update the match. Reload the compositor configuration or restart the session after editing it.

## Troubleshooting

- **OpenBangla is not listed:** log out and back in, then check `ibus list-engine | grep -i OpenBangla`. If it is still missing, check that the OpenBangla package installed successfully.
- **The engine changes but applications receive Latin text:** check `ibus engine`; it should report `OpenBangla`. Confirm IBus started with `--type wayland`, then restart the affected application.
- **Typing stops when suggestions appear:** check the IBus popup's app ID and add the matching non-focused window rule above.
- **Bangla appears as boxes:** install a Bengali font such as Noto Sans Bengali or Hind Siliguri. Font installation is separate from OpenBangla.
