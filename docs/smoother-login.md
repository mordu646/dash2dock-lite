# A smoother login

🇩🇪 [Deutsche Version](smoother-login.de.md)

After logging in, GNOME stuttered just after the desktop appeared. Part of that was the dock being built.

## The cause

The dock waited 0.25 seconds after the extension was loaded and then built itself. At login that is just about when GNOME's startup animation ends, so building the icons and the layout held up a picture that was already fully visible.

## The change

At login the dock is now built as soon as its settings files are read. The screen is still fading in from the dark then, and a hang is harder to see. If you turn the extension on later, everything is as before.

The code is in [`extension.js`](../extension.js) and [`compat.js`](../compat.js).

## What it brings

A separate GNOME 51.2 test session at 2560x1600 with only this extension, five logins each. Counted are pauses in the picture of more than 33 ms, from shortly before the desktop on:

| | Logins with a pause | Longest pause |
|---|---|---|
| Original | 5 of 5 | 90 ms |
| This fork | 0 of 5 | – |

On a MacBook Pro 13" 2020 with Fedora 45, an earlier version of this change was used together with [the same idea for Blur my Shell](https://github.com/mordu646/blur-my-shell/blob/master/docs/smoother-login.md). A stutter was still there but clearly more pleasant than before.

## The downsides

- **The work does not go away.** It falls into the fade-in from the dark, which can stutter more.
- **With several extensions it does not always fit in there.** The [Blur my Shell notes](https://github.com/mordu646/blur-my-shell/blob/master/docs/smoother-login.md) have the numbers for both together.

## What was tested

- The `icon-size` from `config.json` is applied at login. The dock has the same size and number of icons as in the original.
- Turning the extension off during startup, off and on later, and locking and unlocking.
- **Not tested:** several monitors, a `docks` list in `config.json`, and GNOME 45 to 50.

## Install

This version does not list GNOME 51 yet. There, GNOME loads it only with its version check turned off, which applies to all your extensions:

```bash
gsettings set org.gnome.shell disable-extension-version-validation true
```

You need `git`, `make` and `glib2-devel`. `make install` replaces an installed Dash2Dock Animated:

```bash
git clone https://github.com/mordu646/dash2dock-lite.git
cd dash2dock-lite
make install
```

Then log out and back in.

---
The idea came from Nic (mordu). Dash2Dock Animated is by [icedman and contributors](https://github.com/icedman/dash2dock-lite), under the [GPL-3.0](../LICENSE).
