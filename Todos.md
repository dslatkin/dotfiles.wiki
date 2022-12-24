## Automatic updates

Automate system management including running `chezmoi apply` to refresh externals:

- Notes about `.chezmoiexternal.toml`:
  - Zsh example with zsh-specific needs: https://www.chezmoi.io/user-guide/include-files-from-elsewhere/
  - Maybe use v3 API to grab release packages instead of /archive/branch for on GitHub repos: https://stackoverflow.com/a/8378458/9207275
  - Use --progress to show progress bar when downloading externals (and can be set in chezmoi config)
- On Mac, use launchd for automation
  - https://www.launchd.info/
  - https://www.soma-zone.com/LaunchControl/
- On Linux, use anacron since it will queue and combine updates that are
  scheduled when the computer is off or asleep
  - https://askubuntu.com/a/848638/1624642
- Might be able to consolidate homebrew packages into a bundle:
  - [homebrew bundle](https://github.com/Homebrew/homebrew-bundle)
  - [Debian unattended upgrades](https://wiki.debian.org/UnattendedUpgrades) for updating debian packages``

## Linux alt-tab issue

- Implement alt-tab workaround, [best fix I've found is here](https://github.com/lucasresck/gnome-shell-extension-alt-tab-scroll-workaround).
  - That repo also tracks the related issues on the VS Code, Pop, GNOME, Chromium, etc.
  - Honestly it's very annoying and makes me sad using Linux on desktop. Hopefully it gets fixed.

## Add shell helper function for interactive vs. login shell detection

- https://unix.stackexchange.com/a/26782/496182
