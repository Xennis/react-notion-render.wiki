
# Create a release

* Create and merge a commit to update the version in the `package.json` files, e.g. [#52](https://github.com/Xennis/react-notion-render/pull/52).
* [Create a release on GitHub](https://github.com/Xennis/react-notion-render/releases).
* If a release is created a [GitHub pipeline](https://github.com/Xennis/react-notion-render/actions/workflows/release.yml) will automatically publish the packages to NPM. It might take a few minutes until the new version is visible on NPM.

# Update dependencies

In root, the packages and the examples execute: `pnpm update --latest`