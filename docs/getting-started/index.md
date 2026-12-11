# Installation

hh200 is a single static binary for Linux x86_64. Pick whichever channel suits
you; they all ship the same build.

=== "npm"

    ```sh
    npm install -g @mauikut/hh200
    hh200 --version
    ```

=== "Arch Linux (pacman)"

    hh200 has a pacman repository on GitHub Releases. Add it to
    `/etc/pacman.conf`:

    ```ini
    [hh200]
    SigLevel = Optional TrustAll
    Server = https://github.com/tbmreza/hh200/releases/download/pacman
    ```

    ```sh
    sudo pacman -Sy hh200
    hh200 --version
    ```

    `sudo pacman -Syu` picks up new releases and `sudo pacman -R hh200`
    uninstalls it. The packages aren't signed yet, which is what
    `SigLevel = Optional TrustAll` is for.

=== "Install script"

    ```sh
    curl -fsSL https://raw.githubusercontent.com/tbmreza/hh200/main/install.sh | sh
    ```

    This puts the latest release in `~/.local/bin`. Make sure that directory is
    on your `PATH`.

=== "From source"

    You need [stack](https://docs.haskellstack.org) 3.x and the system GMP
    library (`libgmp-dev` on Debian/Ubuntu).

    ```sh
    git clone https://github.com/tbmreza/hh200
    cd hh200/hh200
    stack build --copy-bins   # installs to ~/.local/bin
    ```

## Nightly builds

Every push to `main` that passes the tests is published as the `nightly`
release.

- **pacman:** use the `hh200-nightly` package from its own repository (it
  replaces `hh200`):

    ```ini
    [hh200-nightly]
    SigLevel = Optional TrustAll
    Server = https://github.com/tbmreza/hh200/releases/download/nightly
    ```

- **Install script:** `HH200_VERSION=nightly` makes `install.sh` fetch the
  nightly tarball.

A nightly reports the commit it was built from, e.g.
`hh200 --version` → `0.0.1 (caf194b18f3a)`. The file
[`nightly.txt`](https://github.com/tbmreza/hh200/releases/download/nightly/nightly.txt)
names the commit of the current nightly, so a script can tell whether the
installed build is behind.

## Where hh200 keeps data

Every run is recorded in a SQLite database at
`~/.local/share/hh200/` (`$XDG_DATA_HOME/hh200`), created on first run. Set
`HH200_SQLITE` to put it somewhere else. Uninstalling leaves this directory
alone.

## Editor support

Syntax highlighting and a language server are available for Neovim, VS Code and
others: see [Editors, LSP & MCP](../usage/editors.md).

## Getting help

Ask questions and report bugs in the
[GitHub issues](https://github.com/tbmreza/hh200/issues).

Next: [write your first script](first-script.md).
