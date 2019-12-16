## Environments

We have 4 Lambda deployments:

- `cmr-demo-r2`, deploys the `master` branch. This app 
  contains fake data and is used for demoing the functionality or 
  manual testing.
- `cmr-staging-r2`, deploys the `develop` branch to https://staging.dev.clearmyrecord.org.
- `cmr-production-r1`, deploys the 'master' branch to https://clearmyrecord.org.
  
## Workflow for Contributing

For any new features, refactors, or fixes, make a new branch off of the 
`develop` branch. For example, `feature/my-great-new-feature`. When you are 
ready, make a pull request from the new branch into `develop`.

Any pull request should either be paired on, or should be reviewed by one of
the core Clear My Record developers.

Once you are ready code be deployed from the develop branch to staging or master to production using instructions found [here](https://github.com/codeforamerica/intake-playbooks#creating-and-updating-environments) for how to use Update Lambda Environment from the Tower instance.  

## Updating the Tower SSL Certificate

Follow directions [here](https://docs.google.com/document/d/1cqujy3ZolYpS-O2_ChJBnQILETX61-aLh8N7A5ENZ_g/edit)