# Niri and Umbriel

OpenBangla Keyboard provides Bangla layouts, including Avro Phonetic. IBus connects the OpenBangla engine to applications. Both are required. This guide uses the IBus Wayland frontend, available since IBus 1.5.32.

## Install IBus and OpenBangla

On Fedora, install IBus, its Wayland panel, and its preferences tool.

```sh
sudo dnf install ibus ibus-panel ibus-setup
```

On other distributions, install the corresponding IBus packages, including the Wayland panel and `ibus-setup` if they are packaged separately. Then install OpenBangla for your distribution using the [project's installation guide](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Installing-OpenBangla-Keyboard).

## Start IBus

Run the following from a terminal inside your Niri or Umbriel session. If your session already starts the IBus Wayland frontend, keep its existing startup entry and go straight to the engine check.

```sh
ibus start --type wayland
```

Once IBus starts, check that it can see OpenBangla.

```sh
ibus list-engine --name-only | grep -Fx OpenBangla
```

The check should print `OpenBangla`. If IBus reports that it cannot connect, wait a moment and retry. If IBus lists other engines but leaves out OpenBangla, check that OpenBangla installed successfully, then log out and back in.

### Start automatically on Niri

For a Niri session that runs XDG autostart entries, create the `~/.config/autostart` directory if needed and save this entry as `~/.config/autostart/org.freedesktop.IBus.Panel.Wayland.Gtk3.desktop`. If that file already exists, update it in place.

```ini
[Desktop Entry]
Type=Application
Name=IBus Wayland
Exec=ibus start --type wayland
OnlyShowIn=niri;
NoDisplay=true
```

Log out and back in to apply it. This entry is scoped to Niri and follows the [IBus Niri setup guide](https://github.com/ibus/ibus/wiki/WaylandDesktop#niri-desktop-environment).

### Start automatically on Umbriel

Add `ibus start --type wayland` to the `autostart` array under `[general]` in `~/.config/umbriel/config.toml`. Keep any commands already in the array and use a single `[general]` table. Open a new Umbriel session to apply the change. See the [Umbriel configuration reference](https://docs.noctalia.dev/umbriel/configuration/#general).

```toml
[general]
autostart = ["ibus start --type wayland"]
```

## Select OpenBangla and type

To use the IBus input method menu, open `ibus-setup` once IBus is running. Go to **Input Method → Add → Bengali → OpenBangla Keyboard** and keep your usual keyboard layout in the list.

You can also choose an engine directly and check which one is active.

```sh
ibus engine OpenBangla
ibus engine
```

Open a text field, type `ami` with Avro Phonetic, and press **Space** to commit `আমি`. If you changed layouts, you can select **Avro Phonetic** from the OpenBangla Keyboard app. To return to English (US), run `ibus engine xkb:us::eng`. If you use another layout, run `ibus engine` while that layout is active and use the reported ID in place of `xkb:us::eng`.

If switching prints a `setxkbmap` warning, run `ibus engine` again. IBus can select the engine even when it cannot change the X11 keyboard layout.

## Optional keyboard shortcut

Use a free key combination. The examples use **Super+Shift+Space**. If IBus Preferences also assigns that combination, choose a different shortcut there or in the compositor.

In Niri 25.08 or newer, add this entry inside the `binds` block in `~/.config/niri/config.kdl` or the file it includes for bindings.

```kdl
Super+Shift+Space repeat=false { spawn-sh "if [ \"$(ibus engine)\" = OpenBangla ]; then ibus engine xkb:us::eng; else ibus engine OpenBangla; fi"; }
```

In Umbriel, add this entry under `[keybinds]` in `~/.config/umbriel/config.toml`.

```toml
"Super+Shift+Space" = { action = 'spawn if [ "$(ibus engine)" = OpenBangla ]; then ibus engine xkb:us::eng; else ibus engine OpenBangla; fi', repeat = false }
```

Run `niri validate` or `umbriel config validate` for your compositor. After the config reloads, press the shortcut and run `ibus engine` to check the selected engine. Press it again to switch back.

## If the suggestion window takes focus

Use this rule if the compositor exposes the IBus suggestion popup as a regular window and focuses it when it opens. While the popup is visible, check the app ID using `niri msg windows` or `umbriel windows`. The examples match `ibus-ui-gtk3`. Use the ID reported by your compositor if it differs.

For Niri, add a top-level rule or update your existing rule for that app ID.

```kdl
window-rule {
    match app-id="^ibus-ui-gtk3$"
    open-floating true
    open-focused false
}
```

For Umbriel, add or update the corresponding window rule.

```toml
[[window_rule]]
match.app_id = "^ibus-ui-gtk3$"
default_floating = true
default_focused = false
```

These rules apply when a matching window opens. Wayland input-method popups that do not appear in the window list are outside the scope of these rules. See the [Niri window rules](https://niri-wm.github.io/niri/Configuration:-Window-Rules.html) and [Umbriel placement rules](https://docs.noctalia.dev/umbriel/window-rules-placement/).

## If an application still types Latin letters

Check that `ibus engine` reports `OpenBangla`. This confirms engine selection. To check whether the compositor is delivering text, try another Wayland application that supports text input, such as Foot. Try the native Wayland path with `GTK_IM_MODULE` and `QT_IM_MODULE` unset in the session. See [Fedora's IBus Wayland test instructions](https://fedoraproject.org/wiki/Changes/IBus_1.5.32#How_To_Test).

For a GTK application that still receives Latin letters, try the IBus input module for that application. On Fedora, use `ibus-gtk4` for GTK 4 or `ibus-gtk3` for GTK 3. Quit the application, then start it from a terminal with `GTK_IM_MODULE=ibus` before its usual command. This example uses GNOME Text Editor.

```sh
GTK_IM_MODULE=ibus gnome-text-editor
```

If Bangla characters appear as boxes, install a font with Bengali coverage.
