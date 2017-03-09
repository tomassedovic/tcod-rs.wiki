1. Bump the `tcod` (and/or `tcod-sys` version where appropriate) version following http://semver.org/
1. Bump the version in the Usage part of the README, too!
1. Git commit -m "Bump tcod to $version"
3. Run `make package`
4. Check that `target/package/tcod-$version` appears sane (e.g. it's not taking up 20MB)
6. Create a tag for the new version: `git tag -a -m "Release version v${VERSION}" v$VERSION` (e.g. `git tag v3.4.6`)
6. git push --follow-tags
5. Run `cargo publish`
8. Add the release notes:
   * Go to: https://github.com/tomassedovic/tcod-rs/releases
   * Click the `Draft a new release` button
   * Select the new tag from the `Tag version` dropdown
   * Write the version (without the `v` prefix, e.g. `3.4.6`) as the `Release title`
   * Look through the new commits in this release and write a summary in the release notes section