# labwc + DankMaterialShell configuration

Personal desktop configuration backup for labwc and DankMaterialShell (DMS).

## Contents

- `labwc/`: compositor configuration, startup/shutdown scripts, and environment.
- `systemd/labwc-session.target.d/`: user systemd drop-in to pull in `xdg-desktop-autostart.target`.
- `system-sleep/labwc-scale`: systemd sleep hook to restore scaling after resume.
- `scripts/`: helper scripts for greetd autostart and display scaling (`<user>` placeholder replaces the local username in `labwc-scale-resume-hook`).
- `dms/`: DMS preferences, display profiles, plugin settings, plugin lock metadata,
  and the installed `quickCapture` plugin metadata.

DMS package-update snapshots and machine-specific wallpaper paths are omitted.
Plugin source repositories are not copied; `plugins.lock.json` records the
source repository and pinned commit for reinstalling plugins.

## Restore

Back up existing files first, then copy the desired files into the matching
folders under `~/.config/`. Restart DMS and reload labwc (`labwc --reconfigure`)
after restoring. Review `labwc/autostart` before using it on another machine;
it includes this setup's display-mode and scaling choices.
