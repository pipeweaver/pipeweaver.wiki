This is mostly for my records, to make sure everything goes smoothly, but these are the instructions for creating a new release.


## Pipeweaver
1) Update the Version in Cargo.toml, and run `cargo build`
2) Commit Cargo.toml and Cargo.lock to the repository
3) Run the [Publish Release Draft](https://github.com/pipeweaver/pipeweaver/actions/workflows/release.yml) Action
4) Create the Changelog, and Publish the release.

## Pipeweaver Flatpak
1) Edit `io.github.pipeweaver.yml`, and update the release tag in the `sources` section
2) Edit `io.github.pipeweaver.metainfo.xml` and add the release to the `releases` section
3) Create a release with the tag matching the pipeweaver version
4) When the tag is created, the repo will run a build action, wait until that has completed

## Pipeweaver Repo
1) Run the [Deployment](https://github.com/pipeweaver/pipeweaver-repo/actions/workflows/deploy.yml) workflow

## AUR
1) Download the .tar.gz from the Pipeweaver release, and obtain the `sha512sum`
2) Edit PKGBUILD, Update the `pkgver` to match the release, and update the `sha512sums` to match step 1
3) Run `makepkg --printsrcinfo > .SRCINFO`
4) In a different directory, copy the contents of the repo, and run a test build using `makepkg` 
5) `git add .SRCINFO PKGBUILD`, `git commit` then `git push`