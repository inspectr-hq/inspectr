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

5. Publish the Docker image from GitHub Actions. The matching GitHub Release must already contain the Linux `amd64` and `arm64` binary archives, because the Docker build downloads them.

   - Open **Actions** in the GitHub repository and select **Publish Inspectr Docker image**.
   - Choose **Run workflow** and use the commit containing the version bump.
   - Set `tag` to the version without a `v` prefix, for example `2.0.0`.
   - For a stable release, enable `latest` to publish both `:2.0.0` and `:latest`.
   - Run the workflow and confirm it succeeds.

   The workflow publishes to `ghcr.io/inspectr-hq/inspectr`.
