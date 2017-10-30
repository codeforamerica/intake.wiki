# Releasing & Deploying

## Environments

We have 4 constant Heroku deployments that exist.
- `cmr-demo`, which automatically deploys the `develop` branch. This app 
  contains fake data and is used for demoing the functionality or 
  manual testing.
- `cmr-develop`, which automatically deploys the `develop` branch. This app 
  contains fake data and is used for manual testing.
- `cmr-stage`, which automatically deploys the `develop` branch. This app 
  contains real data synced from the production database and is used for 
  testing new code in a similar environment to prod (particularly migrations) 
  data and is used for manual testing.
- `cmr-prod`, which does not automatically deploy any branches. Code must be
  manually promoted to `cmr-prod` from one of the other deployments. This is
  the main production application.
  
## Workflow for Contributing

For any new features, refactors, or fixes, make a new branch off of the 
`develop` branch. For example, `feature/my-great-new-feature`. When you are 
ready, make a pull request from the new branch into `develop`.

Opening a pull request will automatically create a custom Heroku 
application, where the code can be viewed live. The app will inherit 
settings from `cmr-develop` and will have a name based on the PR number, for
example: `cmr-develop-pr-1125`. Be sure to write a description of the pull 
request that the whole team can understand.

Any pull request should either be paired on, or should be reviewed by one of
the core Clear My Record developers.

Once merged into develop and Travis CI runs, the newly merged code on 
`develop` will be autodeployed to 3 environments: `cmr-demo`, `cmr-develop`,
and `cmr-stage`.

When ready, this new code can be manually promoted to `cmr-prod` using 
Heroku dashboard interface for the `cmr` pipeline. When deploying to 
production, it may be helpful to watch the [live production logs on Paper 
Trail](https://papertrailapp.com/systems/cmr-prod/events).
