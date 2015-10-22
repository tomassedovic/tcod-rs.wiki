1. Bump the `tcod` (and/or `tcod-sys` version where appropriate) version following http://semver.org/
1. Bump the version in the Usage part of the README, too!
2. Push the bump commit to github: `git push`
3. Run `git clean -x -f -d && cargo package`
4. Check that `target/package/tcod-$version` appears sane (e.g. it's not taking up 20MB)
5. Run `cargo publish`
6. Create a tag for the new version: `git tag v$version` (e.g. `git tag v3.4.6`)
7. Push the the tag: `git push --tags`
8. Add the release notes:
   * Go to: https://github.com/tomassedovic/tcod-rs/releases
   * Click the `Draft a new release` button
   * Select the new tag from the `Tag version` dropdown
   * Write the version (without the `v` prefix, e.g. `3.4.6`) as the `Release title`
   * Look through the new commits in this release and write a summary in the release notes section