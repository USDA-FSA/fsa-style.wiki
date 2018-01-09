1. Bump semver number in `package.json`
1. Edit references to version number:
    1. [In title of index.html](http://usda-fsa.github.io/fsa-style/)
    1. [README.md](https://github.com/USDA-FSA/fsa-style/blob/master/README.md)
    1. https://github.com/USDA-FSA/fsa-design-system/blob/gh-pages/getting-started/index.md
1. Commit those changes and push `develop`
1. Merge to `master` (from `develop`)
1. Create tag from `master` to `x.x.x`
1. Push new tag to origin
1. `npm run deploy` Deploys dist to gh-pages
    * May need to use GitBash or GitShell to perform do to association with ssh key.
        * https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account
    * Validate at http://usda-fsa.github.io/fsa-style/ (might take more than a handful of minutes).
1. `grunt compress` - creates a versioned ZIP of dist in `/published/` (which is not committed)
1. [Draft a new Release](https://github.com/USDA-FSA/fsa-style/releases)
    1. Tag and title are identical, e.g. "0.2.7" (note, *not* "v0.2.7")
    1. Add Release Notes
    1. Attach ZIP (from `/published/`)
    1. Publish Release
1. `npm publish`
    * Validate at https://www.npmjs.com/package/fsa-style
1. Update fsa-design-system to new version
