# Migrating these configs to Omarchy

Omarchy was not installed on the machine this was written on, so everything about Omarchy below is
from memory of its documented layout. Verify against a real install (`SUPER+K` shows its keybinds;
defaults live in `~/.local/share/omarchy/default/`). Rule of thumb: **never edit
`~/.local/share/omarchy`** (it is overwritten on update). Put overrides in `~/.config`.

## Big difference: Lua vs hyprlang

`hypr/.config/hypr/hyprland.lua` uses the new Hyprland Lua API. Omarchy's `~/.config/hypr/hyprland.conf`
sources hyprlang files, so your Lua file won't be loaded. Your `hyprland.conf` / `hyprland.conf.bak` /
`machine-specific/*.conf` files are the pre-Lua versions and are the better starting point.
Don't replace Omarchy's `hyprland.conf`; add to the override files it already sources.

## App mapping

| Yours | Omarchy default | Action |
|---|---|---|
| fuzzel / tofi (launcher + dmenu) | Walker (`SUPER+SPACE`), `omarchy-menu` (`SUPER+ALT+SPACE`) | Drop both. Re-do OTP/power menus (below) |
| ghostty | Alacritty (ghostty is selectable in newer versions) | Keep ghostty only if you want it; set `$terminal` in `bindings.conf`. Carry over `background-opacity = .9` |
| mako | mako (themed by Omarchy) | Keep `default-timeout=5000` in a mako override; leave colors to the theme |
| waybar | waybar (themed) | Merge your modules into `~/.config/waybar/config.jsonc` (below) |
| hyprlock + `m42.jpg` + StretchPro fonts | hyprlock, theme-driven | Optional: replace `~/.config/hypr/hyprlock.conf` |
| hyprpaper | swaybg via theme backgrounds | Drop; put images in `~/.config/omarchy/backgrounds/<theme>/` and switch with the theme menu |
| thunar | nautilus | Set `$fileManager` or just use Nautilus |
| firefox (profiles) | chromium | Keep firefox, see "Browser" |
| sddm + astronaut theme | sddm autologin + Plymouth | Keep or drop; Omarchy expects its own login flow |
| doas alias (`sudo='doas'`) | sudo | Drop the alias, or install `opendoas` yourself |
| blueman, pavucontrol | bluetui, wiremix (TUIs, via waybar clicks) | Drop, or keep your waybar `on-click` pointing at them |
| `pkglist.txt` | -- | Use as a checklist; install what you still need with `pacman`/`yay` |

## Hyprland overrides (`~/.config/hypr/`)

**monitors.conf**: port `machine-specific/*.conf`. Omarchy has no per-host loader, so either keep one
`monitors.conf` per machine, or source by hostname:

```
# monitors.conf (desktop, from bl-desktop.lua)
monitor = DP-1, preferred, 0x0, 1.25
monitor = DP-2, preferred, 3072x0, 1.25
# laptop (bl-laptop.lua)
# monitor = eDP-1, preferred, auto, 1.5
```

**workspaces / windows** (your named, pinned workspaces):

```
workspace = 1, defaultName:1:Personal, monitor:DP-2
workspace = 2, defaultName:2:IPMTech,  monitor:DP-2
workspace = 3, defaultName:3:DOI,      monitor:DP-2
workspace = 4, defaultName:4:Admin,    monitor:DP-2
workspace = 5, defaultName:5:Media,    monitor:DP-1
workspace = 6, defaultName:6:Coding,   monitor:DP-1
workspace = 7, defaultName:7:Remote,   monitor:DP-2
workspace = 8, defaultName:8:Media Rip
workspace = 9, defaultName:9:Misc
workspace = 10, defaultName:10:Laptop, monitor:DP-1
windowrule = workspace 7, match:class ^(org.remmina.Remmina)$
windowrule = float on, match:class ^(org.pulseaudio.pavucontrol|blueman-manager|qalculate-gtk)$
```

(Window-rule syntax changed in recent Hyprland; match what Omarchy's own `windows.conf` uses.)
Note named workspaces break Omarchy's waybar workspace icons and any script that assumes numeric names.

**input.conf / looknfeel.conf**: `epic-mouse-v1` sensitivity -0.5, 3-finger workspace swipe, gaps 2/5, border 2,
rounding 5. Omarchy's look is theme-driven, so only keep these if you care.

## Keybinds (`bindings.conf`)

Your binds conflict with Omarchy's in a few places. Decide per row.

| Action | Yours | Omarchy default | Suggestion |
|---|---|---|---|
| Terminal | `SUPER+RETURN` | `SUPER+RETURN` | same |
| Close window | `SUPER+Q` | `SUPER+W` | add `SUPER+Q` too, or learn `SUPER+W` |
| Launcher | `SUPER+D` | `SUPER+SPACE` | `bindd = SUPER, D, Launcher, exec, omarchy-launch-walker` |
| File manager | `SUPER+F` | `SUPER+F` | same |
| Browser | `SUPER+W` | `SUPER+B` | move yours to `SUPER+B` (below) |
| Toggle float | `SUPER+V` | `SUPER+V` | same |
| Toggle split | `SUPER+J` | `SUPER+J` | same |
| Lock | `SUPER+SHIFT+L` | `SUPER+CTRL+L` | add yours |
| Exit session | `SUPER+M` | `SUPER+ESCAPE` menu | use the system menu |
| Workspaces 1-10, move with SHIFT | same | same | nothing to do |
| Scratchpad `SUPER+S` | yes | yes (scratchpad) | check for clash |
| Media/volume/brightness keys | yes | yes (via SwayOSD) | drop yours |
| Move workspace to monitor `SUPER+CTRL+SHIFT+←/→` | yes | no | keep |

To remove a default bind, use `unbind = SUPER, W` before your own `bindd`/`bind`.

## Browser: per-workspace Firefox profiles

Omarchy's browser bind runs `omarchy-launch-browser` (Chromium). Keep your script
(`hypr/.config/hypr/scripts/firefoxprofile.sh`, it calls `hyprctl activeworkspace` and `firefox -P`) and bind it:

```
unbind = SUPER, B
bindd = SUPER, B, Firefox profile for workspace, exec, ~/.config/hypr/scripts/firefoxprofile.sh
```

Since the script matches workspace names like `1:Personal`, it only works if you keep the named workspaces above.
Install `firefox`; Omarchy's webapp launchers still use Chromium.

## Waybar

Omarchy owns `~/.config/waybar/config.jsonc` and `style.css`. Don't replace them. Add your extra modules:

- `custom/otp` (needs `otp-tui` in PATH, `otp-tui agent run` autostarted, and `signal: 8` for refresh)
- `custom/power` pointing at your menu script (or Omarchy's `omarchy-menu system`)
- optional: CPU frequency format, memory warn/critical states, network bandwidth text
- bluetooth click: `omarchy-launch-bluetooth` (bluetui) replaces `rofi-bluetooth`
- Fix typo in your current config: `"intrval"` should be `"interval"`

## OTP menu and power menu (fuzzel → Walker)

`otp-tui/.config/otp-tui/otp-menu.sh` and `hypr/.config/hypr/scripts/power_menu.sh` call `fuzzel --dmenu`.
Walker's equivalent: `walker --dmenu --placeholder "Account"`. Differences to handle:

- Walker has no `--password` mode or `--with-nth/--accept-nth`, so for the OTP script show the label list and
  map back to the id with `jq`/`cut`, and get the PIN with another method (e.g. `gum input --password` in a terminal, or
  `walker --dmenu` with the typed text visible).
- Use `omarchy-menu system` instead of your power menu if you don't need your exact entries.
- Alternative that avoids all porting: keep `fuzzel` installed just for these two scripts.

## Autostart (`autostart.conf`)

```
exec-once = otp-tui agent run
exec-once = nextcloud --background
```

(Mako, waybar, hypridle, swayosd are started by Omarchy already.)

## Suggested order

1. Install Omarchy, then clone these dotfiles to `~/dotfiles-hypr`. Don't `stow hypr`; it would clobber Omarchy's `~/.config/hypr`.
2. Add monitors, workspaces, and bindings overrides above.
3. Merge waybar modules, test, then port the two fuzzel scripts.
4. Install leftover packages from `arch-packages/pkglist.txt` (the fonts list is long; likely skip most).
