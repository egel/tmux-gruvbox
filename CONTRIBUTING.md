# Contributing

Thanks for considering to contribute to this theme. This document describes how to set the project up locally and which tools help keep the codebase clean.

## Development

To run project locally:

1.  Clone the repository to a desired place

    ```bash
    cd $HOME/projects/
    git clone ...
    ```

1.  Create a symlink to the cloned repository (best in the standard [TPM][github-tpm] plugin directory):

    ```bash
    # cd to tmux plugin directory
    cd ~/.tmux/plugins/

    # create symlink to cloned repo
    ln -sf $HOME/projects/tmux-gruvbox/ tmux-gruvbox
    ```

1.  and in `~/.tmux.conf` set

    ```bash
    # ~/.tmux.conf
    set -g @plugin 'egel/tmux-gruvbox'
    # set desired options...
    set -g @tmux-gruvbox 'dark'
    ```

### Linters & formatters

To keep the files clean, we use a few programs to help us achieve it:

1.  Editorconfig (make sure your editor has it)
2.  Markdown (prettier/prettierd)
3.  Shell (shellcheck, shfmt)

[github-tpm]: https://github.com/tmux-plugins/tpm
