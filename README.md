# Personal Herdr Settings

My personal Herdr setup, including a Dracula theme, custom keybindings, and the plugins I use.

- `herdr/config.toml` — theme, UI preferences, and keybindings.
- `herdr/plugins.txt` — external plugins and pinned refs.
- `prefix+g` opens the standalone [Rust Agent Picker](https://github.com/kungbi/herdr-agent-picker) pinned in `herdr/plugins.txt`.

This is a personal configuration backup, not a general-purpose setup guide. Adjust it to your own environment before using it.

Credentials, local environment files, and running sessions are not included or synced.

## Agent Picker

On macOS the popup switches from Korean to the last ASCII keyboard for `j` and
`k`. Closing it restores the previous input source unless you changed it yourself.

Build the pinned source before linking it. The GitHub source checkout does not
include a binary. With Rust, SQLite and fzf installed, run this from the settings
repository root in a shell with the Herdr server running.

```sh
(
  set -eu
  ref=$(awk '$1 == "kungbi/herdr-agent-picker" { print $2 }' herdr/plugins.txt)
  test -n "$ref"
  dir="${XDG_DATA_HOME:-$HOME/.local/share}/herdr-agent-picker/$ref"
  if [ ! -d "$dir/.git" ]; then
    git clone https://github.com/kungbi/herdr-agent-picker.git "$dir"
  fi
  cd "$dir"
  git checkout --detach "$ref"
  sh ./run build
  sh ./run check
  herdr plugin link "$PWD" --enabled
)
```

Keep the linked directory in place. The provided `herdr/config.toml` already
maps `prefix+g` to `agent-picker.open`.
