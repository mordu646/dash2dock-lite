# A smoother login

🇩🇪 [Deutsche Version](smoother-login.de.md)

After logging in, GNOME stuttered just after the desktop appeared. Part of that was the dock being built.

## The cause

The dock waited 0.25 seconds after the extension was loaded and then built itself. At login that is just about when GNOME's startup animation ends, so building the icons and the layout held up a picture that was already fully visible.

## The change

1. **No more fixed wait:** At login the dock is built as soon as its settings files are read ([pull request 412](https://github.com/icedman/dash2dock-lite/pull/412)). In this fork it waits until GNOME has nothing else to do.
2. **Fill it out of sight:** When an icon is added, GNOME often styles its neighbours again too. With a visible dock this adds up, so it is filled while hidden.
3. **Show it in small steps:** Then one icon after the other is added, whenever GNOME has nothing else to do. GNOME can draw frames in between.

You see none of this, the dock appears as always. If you turn the extension on later, it is built the same way.

The code is in [`extension.js`](../extension.js), [`dock.js`](../dock.js) and [`compat.js`](../compat.js).

## What it brings

Measured on 27 December 2026 in a separate GNOME 51.2 test session at 2560x1600.

**On the desktop**, with only this extension, 20 logins each. Counted are hangs of more than 28 ms:

| | Logins with a hang | Longest hang |
|---|---|---|
| Original | 13 of 20 | 113 ms |
| This fork | 0 of 20 | – |

**During the fade-in**, the longest pause in the picture, median of 15 logins each:

| | Point 1 only | This fork |
|---|---|---|
| Together with Blur my Shell | 74 ms | 30 ms |
| Together with four other extensions | 125 ms | 90 ms |

With only the dock, point 1 is already enough in the test.

On a MacBook Pro 13" 2020 with Fedora 45, together with [the same idea for Blur my Shell](https://github.com/mordu646/blur-my-shell/blob/master/docs/smoother-login.md), the login first felt "clearly smoother" with this version. A small stutter is left.

## What did not work

One more change was meant to make it even smoother and made it worse.

- **The idea:** On the MacBook the dock was only built about 0.2 seconds after the desktop, because it had to wait behind other tasks. So it was given priority, to be ready before that.
- **What happened:** Three out of three logins had a big stutter, just as GNOME zooms the desktop out. From loading the extensions to the finished desktop it took 490 to 640 ms instead of about 310 ms. With the version before, the stutter was much weaker again.
- **Why the test did not show it:** The test session is less busy, so the dock always started early there and both versions looked the same. We also took pauses before the finished desktop too lightly: with [Settle](https://github.com/mordu646/settle-lockscreen) the picture is already bright and moving by then.
- **What came of it:** The change is out of this fork, and [pull request 413](https://github.com/icedman/dash2dock-lite/pull/413) is withdrawn. New versions now run on a real computer before we offer them.

## The downsides

- **The work does not go away.** Depending on the computer, it falls into GNOME's startup animation or shortly after it. Both can still stutter a little.
- **Pull request 412 alone may be affected too.** It also builds the dock during the startup animation. On the MacBook an earlier version of it did better than the original, but only together with the change to Blur my Shell.
- **It is no guarantee.** If the computer is very busy at login, some of it still reaches the desktop.
- **Filling the dock uses an internal GNOME function** (`Dash._redisplay`). Should it ever be missing, the dock is built as with point 1 alone.

## What was tested

- The `icon-size` from `config.json` is applied at login. The dock has the same size and number of icons as in the original.
- The look, the icon positions and the movement under the pointer are the same as before.
- Turning the extension off and on, also in the middle of the setup.
- Locking and unlocking, so far only with point 1.
- **Not tested:** several monitors, a dock at the side, autohide, a `docks` list in `config.json`, and GNOME 45 to 50.

## Install

The package is for GNOME 45 to 51, but was only tested with 51 (Fedora 45). It includes the original's changes for GNOME 51.

```bash
curl -LO https://github.com/mordu646/dash2dock-lite/releases/download/v50.1-mordu.1/dash2dock-lite-mordu.zip
gnome-extensions install --force dash2dock-lite-mordu.zip
```

Log out and back in, then:

```bash
gnome-extensions enable dash2dock-lite@icedman.github.com
```

- **It is a pre-release.** This package passed the test session, but has not run on a real computer yet. The dock's login code is the same as on the MacBook, the original's GNOME 51 changes are new here.
- **It takes the place of the original.** Both have the same ID, so only one can be installed, and your settings stay.
- **There are no automatic updates.** New versions are on the [releases page](https://github.com/mordu646/dash2dock-lite/releases). If you install the original again, it replaces this one.
- **To remove it:** `gnome-extensions uninstall dash2dock-lite@icedman.github.com`

---
The idea came from Nic (mordu). Dash2Dock Animated is by [icedman and contributors](https://github.com/icedman/dash2dock-lite), under the [GPL-3.0](../LICENSE).
