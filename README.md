# Ferrix packages

Ferrix's development package repository, served by GitHub Pages at
https://ferrix-os.github.io/packages/. One directory per architecture:
`index.toml`, the packages it names, and a `.fxsig` signature beside each.

The files are written by `cargo xtask repo-build` in
[ferrix-os/ferrix](https://github.com/ferrix-os/ferrix) and checked with
`cargo xtask repo-check` (docs/PACKAGES.md §3.3). They are signed with a
development key, which only development images (`fast`, `desktop`) trust;
nothing here is a release. Do not commit to this repository by hand.
