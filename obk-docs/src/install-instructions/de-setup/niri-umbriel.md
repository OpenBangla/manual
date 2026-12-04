# Niri and Umbriel

OpenBangla Keyboard converts keystrokes to Bangla and provides layouts such as Avro Phonetic. IBus is the service that connects the OpenBangla engine to applications. This guide uses IBus 1.5.32 or newer for the Wayland input method.

## Install IBus and OpenBangla

On Fedora, install IBus, its Wayland panel, and its preferences tool.

```sh
sudo dnf install ibus ibus-panel ibus-setup
```

On other distributions, install the corresponding IBus packages, including the Wayland panel and `ibus-setup` if they are packaged separately. Then install OpenBangla using the [project's installation guide](https://github.com/OpenBangla/OpenBangla-Keyboard/wiki/Installing-OpenBangla-Keyboard). Check the package's supported distribution and version before using a release binary.

## Start IBus

Run these commands from a terminal **inside** your Niri or Umbriel session. If IBus already starts in Wayland mode, skip the first command and keep your existing startup entry.

```sh
ibus start --type wayland
ibus list-engine --name-only | grep -Fx OpenBangla
```

The second command should print `OpenBangla`. If it does not, check that the engine package was installed and try again after logging out and back in.

### Start automatically on Niri

For a Niri session that runs XDG autostart entries, create the `~/.config/autostart` directory if needed and save this entry as `~/.config/autostart/org.freedesktop.IBus.Panel.Wayland.Gtk3.desktop`.

```ini
[Desktop Entry]
Type=Application
Name=IBus Wayland
Exec=ibus start --type wayland
OnlyShowIn=niri;
NoDisplay=true
```

Log out and back in to apply it. The [IBus Niri setup guide](https://github.com/ibus/ibus/wiki/WaylandDesktop#niri-desktop-environment) documents this approach.

### Start automatically on Umbriel

Add `ibus start --type wayland` to the `autostart` array under `[general]` in `~/.config/umbriel/config.toml`. Keep any commands already in the array. Open a new Umbriel session to apply the change. See the [Umbriel configuration reference](https://docs.noctalia.dev/umbriel/configuration/#general).

```toml
[general]
autostart = ["ibus start --type wayland"]
```

## Select OpenBangla and type

Once IBus is running, open `ibus-setup`. Go to **Input Method → Add → Bengali → OpenBangla Keyboard** to add it to the IBus switcher. If you use the switcher, keep your usual keyboard layout in the list as well.

You can also choose an engine directly and check which one is active.

```sh
ibus engine OpenBangla
ibus engine
```

Open a text editor, type `ami` with Avro Phonetic, and press **Space** to commit `আমি`. To return to English (US), run `ibus engine xkb:us::eng`. If you use another layout, run `ibus engine` while that layout is active and use the reported ID in the commands and examples below.

If switching prints a `setxkbmap` warning, run `ibus engine` again. IBus can select the engine even when it cannot change the X11 keyboard layout.

## Optional keyboard shortcut

Use a free key combination. The examples use **Super+Shift+Space**. If IBus Preferences also assigns that combination, choose a different shortcut there or in the compositor.

In Niri, add this entry inside your existing `binds` block.

```kdl
Super+Shift+Space repeat=false { spawn-sh "if [ \"$(ibus engine)\" = OpenBangla ]; then ibus engine xkb:us::eng; else ibus engine OpenBangla; fi"; }
```

In Umbriel, add this entry under your existing `[keybinds]` table.

```toml
"Super+Shift+Space" = { action = 'spawn if [ "$(ibus engine)" = OpenBangla ]; then ibus engine xkb:us::eng; else ibus engine OpenBangla; fi', repeat = false }
```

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

Check that `ibus engine` reports `OpenBangla`, then try another Wayland application. For a GTK application that still does not receive Bangla, try the IBus input module for that application. On Fedora the module is in `ibus-gtk4` for GTK 4 or `ibus-gtk3` for GTK 3. Quit the application first, then launch it from a terminal with `GTK_IM_MODULE=ibus` before its usual command.

If Bangla characters appear as boxes, install a font with Bengali coverage.
