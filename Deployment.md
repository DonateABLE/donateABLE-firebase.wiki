# Deployment

Merge the master branch into the production branch before deploying new changes. Once new changes are merged, execute the `firebase deploy` command from the command line. You will need the [firebase CLI](https://firebase.google.com/docs/cli/) to do this. If deploy is failing check linter errors and warnings from ESLint. 

You can check out how I set up the build before deployment in [firebase.json](https://github.com/zwzn/turboslug/blob/master/firebase.json) and how I set up CI builds in the [workflow](https://github.com/zwzn/turboslug/blob/master/.github/workflows/publish.yml).