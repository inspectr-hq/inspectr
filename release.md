# Release

Releasing Inspectr means bumping the npm package version and publishing the package.

1. Choose the next semantic version, then update `package.json` and `package-lock.json` together. For example:

   ```bash
   npm version patch --no-git-tag-version
   ```

   Use `minor` or `major` instead of `patch` when appropriate. This updates both version fields without creating a Git tag.

2. Review and commit the version bump, then push the commit.

3. Publish to npm:

   ```bash
   npm run release
   ```

   This runs `npm publish --access public`. Make sure you are signed in to npm and authorized to publish `@inspectr/inspectr`.

4. Confirm the new version is available:

   ```bash
   npm view @inspectr/inspectr version
   ```
