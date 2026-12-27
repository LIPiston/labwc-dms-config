# labwc + DankMaterialShell configuration

Personal desktop configuration backup for labwc and DankMaterialShell (DMS).

## Contents

- `labwc/`: compositor configuration, startup/shutdown scripts, and environment.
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
