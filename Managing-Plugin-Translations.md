The plugin translation in different languages is handled through Transifex.

We have an integration in place between Transifex and Github, to push/pull translations whenever they are updated. This integration is synced on the long-lived branch called `transifex`.

## What to do on a WP Rocket version with new/updated strings
### Merge the version branch into the transifex branch
This step ensures that the transifex branch is up to date with the current version worked on.
### Update the pot file
For this step, you need to use POEdit to open the `languages/rocket.pot` file, and update the file from the sources.
### Sync the changes
When you are done with these, you can commit & push the changes to the `transifex` branch. The Transifex/Github integration will automatically send the new/updated strings to Transifex.

## Including new translations into the version branch
### Auto Pull Requests from Transifex
Everytime a translation is completed on Transifex, a new pull request will be opened for the corresponding language on Github, with the base branch being the `transifex` branch.

It will only contain changes in the `.po` file corresponding to this language. It can be merged safely, tagging the PR with the `i18n` label and the milestone for the version.

### Generating the mo files
The `.mo` files must be manually generated, using the script `bin/makemo.sh` in the repository.

### Sync the translations in the version branch
Once the po/mo files are updated, you can create a pull request from the transifex branch to the version branch to add the updated translations.