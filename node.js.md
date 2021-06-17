# Node.js
## NPM

### bumping versions easily

We can bump the version of an app in the `package.json` file with the command `npm version patch|minor|major`.

[documentation](https://docs.npmjs.com/cli/v7/commands/npm-version)

We can automate this in CI/CD by using a short script

```bash
#!/bin/sh

if git log -1 --pretty="%s" | grep "minor:"
then
        npm version minor -m "bumping package version to %s"
elif git log -1 --pretty="%s" | grep "major:"
then
        npm version major -m "bumping package version to %s"
else
        npm version patch -m "bumping package version to %s"
fi
```

For pushing the changes to the file back to the repo we can use a github action like [https://github.com/marketplace/actions/github-push](https://github.com/marketplace/actions/github-push).

### Linking local packages

don't install locally, instead use npm link.

Run `npm link` in the module folder. Then run `npm link <name of package` in the project folder.

## ESLint

You might have strange problems in linked modules. Set up a .eslintignore file with the following to fix

```
**/dist/*
```