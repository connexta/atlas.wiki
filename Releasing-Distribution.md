**Creating an NPM account for the first time**
1. Create a user at https://www.npmjs.com
1. In a terminal run npm adduser then follow the prompts asking for your new username, password, and email for the account.

**Releasing**
1. Go to https://github.com/connexta/atlas, click "x releases". Note the tag of the latest version.
2. Click "Draft a new release" and in the tag version and name put the tag of the latest release but incremented. (If latest is v0.0.46, probably put v0.0.47)
3. Click "Publish release"
4. Checkout the repo at the newly created tag.
5. Open the package.json and change the version to your newly chosen version.
6. Run yarn build && npm publish dist

   a. If this fails, ask @andrewkfiedler to give your npm user permission.
7. Push the version bump to master