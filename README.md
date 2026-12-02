# Fokus

A pastel focus timer for the Mac. Set how long you focus and how long you rest,
list what the session is for and tick it off as you go. Fokus keeps the time,
shows how much of the session is done, and keeps every finished session in
History.

## Getting it

Paste this into Terminal (quit Fokus first if it is already installed):

```
curl -fsSL https://github.com/NM193/fokus/releases/latest/download/Fokus.app.tar.gz | tar -xz -C /Applications && open /Applications/Fokus.app
```

Installed that way, it opens straight away.

Or download the `.dmg` from the
[latest release](https://github.com/NM193/fokus/releases/latest). Fokus is not
signed by Apple, so macOS stops its first open. Go to
**System Settings → Privacy & Security** and click **Open Anyway**, or paste
this into Terminal once:

```
xattr -dr com.apple.quarantine /Applications/Fokus.app
```

It runs on Apple Silicon and Intel Macs with macOS 11 or later.

## Updates

**Settings → Updates** shows which version you have and checks for a new one.
Updates arrive inside the app.
