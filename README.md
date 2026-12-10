# dotfiles

Personal dotfiles managed with a [bare git repository](https://www.atlassian.com/git/tutorials/dotfiles).

## Prerequisites

Make sure these are installed before cloning:

- git
- mise
- python

## Setup

```bash
git clone --bare '<repo-url>' "$HOME/.dotfiles"
git -C "$HOME" --git-dir=.dotfiles/ --work-tree=. checkout HEAD -- .gitconfig .config/git/filters/
git -C "$HOME" --git-dir=.dotfiles/ --work-tree=. checkout HEAD -- .
alias dot='"$HOME/.config/dotfiles/dot"'
dot -C "$HOME" submodule update --init
dot apply
```

## Usage

```bash
dot sync    # Fast-forward pull and apply; stop on drift
dot apply   # Apply all with backups; pass an ID for one
dot export  # Regenerate the fragment from live settings
dot -C "$HOME" submodule update --remote
```

## License

Licensed under the [ISC License](LICENSE). Files with existing license headers retain their original license.
