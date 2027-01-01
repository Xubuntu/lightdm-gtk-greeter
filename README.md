# LightDM GTK Greeter
**LightDM GTK Greeter** is a greeter that has moderate requirements (GTK).

This project is one of many greeters for [LightDM](https://github.com/canonical/lightdm).

## About LightDM

LightDM is a cross-desktop display manager. A display manager is a daemon that:

- Runs display servers (e.g. X) where necessary.
- Runs greeters to allow users to pick which user account and session type to use.
- Allows greeters to perform authentication using PAM.
- Runs session processes once authentication is complete.
- Provides remote graphical login options.

Key features of LightDM are:
- Cross-desktop - supports different desktop technologies.
- Supports different display technologies (X, Mir, Wayland ...).
- Lightweight - low memory usage and fast performance.
- Guest sessions.
- Supports remote login (incoming - XDMCP, VNC, outgoing - XDMCP, pluggable).
- Comprehensive test suite.

## Configuration

LightDM configuration is provided by the following files:

```
/usr/share/lightdm/lightdm.conf.d/*.conf
/etc/lightdm/lightdm.conf.d/*.conf
/etc/lightdm/lightdm.conf
```

**LightDM GTK Greeter uses `lightdm-gtk-greeter.conf` for its configuration.**

System provided configuration should be stored in `/usr/share/lightdm/lightdm.conf.d/`. System administrators can override this configuration by adding files to `/etc/lightdm/lightdm.conf.d/` and `/etc/lightdm/lightdm.conf`. Files are read in the above order and combined together to make the LightDM configuration.

For example, if a sysadmin wanted to override the system configured default session (provided in `/usr/share/lightdm/lightdm.conf.d`) they should make a file `/etc/lightdm/lightdm.conf.d/50-myconfig.conf` with the following:

```
[Seat:*]
user-session=mysession
```

Configuration is in keyfile format. For most installations you will want to change the keys in the `[Seat:*]` section as this applies to all seats on the system (normally just one). A configuration file showing all the possible keys is provided in [`data/lightdm.conf`](https://github.com/Canonical/lightdm/blob/master/data/lightdm.conf).

## Local patches

This fork carries two fixes on top of upstream 2.0.9 for
[Debian bug #909019](https://bugs.debian.org/909019) — password text
typed before the PAM prompt arrives gets discarded:

- `62cbd34` — `process_prompts()` no longer clears `password_entry`
  unless its contents were already submitted, so keystrokes typed into
  the entry early are kept.
- `c3839f6` (+ follow-ups) — while no prompt is active, printable
  keystrokes (and Backspace) aimed at the user list, the bare window,
  the login/cancel buttons, or nothing at all are buffered into
  whichever entry answers the next prompt, which is shown on first
  keystroke. This covers every gap where typing is swallowed by the
  combo's typeahead search: greeter start, after a failed attempt,
  after a cancel, mid-cancel (`prompt_active` can outlive the dying
  authentication), and the async `authenticate()` round-trip — the gate
  is "no prompt active" rather than `in_authentication`, which left all
  those windows open. The target is decided from the combo's selected
  user plus `authentication_user`: a real user gets a password prompt,
  `*other` buffers into `username_entry` until its username submits a
  real name (then it switches to `password_entry`), and `*guest` never
  prompts. Buffered text is per-identity — changing the selected or
  authenticated user wipes both entries so a stale password cannot ride
  into another account's prompt.

Local builds are versioned `2.0.9-1+bug909019[.N]` and installed with
`apt-mark hold` so Debian updates do not replace the patched greeter;
`~/build-greeter/fix-909019.sh` documents the build-and-repack flow.

## Questions

Questions about LightDM and LightDM GTK Greeter should be asked on the [mailing list](https://lists.freedesktop.org/mailman/listinfo/lightdm). All questions are welcome.

[Stack Overflow](https://stackoverflow.com/search?q=lightdm) and [Ask Ubuntu](https://askubuntu.com/search?q=lightdm) are good sites for frequently asked questions.

## Links
 - [Homepage](https://github.com/xubuntu/lightdm-gtk-greeter)
 - [Releases](https://github.com/xubuntu/lightdm-gtk-greeter/releases)
 - [Bug Reports](https://github.com/xubuntu/lightdm-gtk-greeter/issues)
 - [Translations](https://explore.transifex.com/xubuntu/lightdm-gtk-greeter/)

