# SDK Release Process

This is a brief step-by-step guide of things that should be done to release a new version of the npm package. Please note that to publish a new version of the npm package, your npm account has to be included into the collaborators list of Kentico organization.

## Stable release
1. Create a new release branch from `master`. For example: `release-x.x.x`.
2. Test that everything is OK and works as expected.
3. Inside the CHANGELOG file, create a new version tag, for example: `[1.2.3]` and put this link below the `[Unreleased]` tag, so that all unreleased changes are located under the newly created tag. At the end of the file, create a link for a new tag (`[1.2.3](https://...)`).
4. Run `npm version [patch|minor|major]` to update package version and create a new tag.
5. Push your changes to git and create a PR.
6. Try publishing the package using `npm publish --dry-run` to check that everything is OK.
7. If everything is OK, publish the new version of the npm package using `npm publish`.
8. Merge your PR to master.
9. On GitHub create new tag and release (use version as its name).

## Dev release (dev, alpha, beta, next)
1. Create a new release branch from master or from your working branch. For example: `release-x.x.x-alpha.x`.
2. Test that everything is OK and works as expected.
3. Run `npm version [prerelease|prepatch|preminor|premajor] --preid=[alpha|beta|next|rc|etc.]`
4. Push your changes to git and create a new PR.
5. Publish the package using `npm publish --tag [alpha|beta|next|dev]`.
6. Merge your PR.

## Additional information
* [npm-version](https://docs.npmjs.com/cli/v7/commands/npm-version)
* [npm-dist-tag](https://docs.npmjs.com/cli/v7/commands/npm-dist-tag)
* [npm-publish](https://docs.npmjs.com/cli/v7/commands/npm-publish)



