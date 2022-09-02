# REQUIREMENTS
 - DB_NAME, ORG_NAME (matching pscale details)
 - PLANETSCALE_SERVICE_TOKEN, PLANETSCALE_SERVICE_TOKEN_ID (get this from pscale)

these are github secrets

# GETTING STARTED

There are 4 workflows related to app deployment

## db-pr-branches.yml

this is in charge of creating a new db branch and pr-app when a pr is opened so you can view the changes in isolation, this branch is deleted when the app is deleted (pr closed), it runs when the branch is prefixed with db/**. runs on [opened, reopened, synchronize, edited]. it's basically a preview of the feature, dont forget to delete your branches.

## pr-branches.yml

this is in charge of creating a new pr-app when a pr is opened, it runs if a branch is not prefixed with db/**, the pr branch app is connected to the staging db. runs on [opened, reopened, synchronize, edited]. it runs if the base_ref (target of the pr) is not main/release

## deploy.yml

this runs on pull request [opened, reopened, synchronize, edited, closed], it is in charge of all the tests (vitest, cypress, eslint, etc)
it also builds staging/release/main if the head_ref (base branch of the pr) and base_ref are correct (you can view them in the 'Get PR details' step and you can view the conditions in the code). 

* Please note, release, main and staging are only deployed if the pr is merged
* Please note, When you deploy to release(pr closed) it will push the schema change to release then create a deployment request and merge it into main-shadow.
* Please note, When you deploy to production (pr closed) it will push the schema change to production then create a deployment request and merge it into main

## destroy-apps.yml

this is in charge of destroying the app, it will not destroy any apps if if the db-pr branches step has not run to completion

# USING IT
1) open pr 
2) merge pr into staging
3) merge staging into release
4) merge release into production
5) approve/delete deploy request on pscale
6) delete db branch via pscale

# QUIRKS

- NUMBER ONE QUIRK - DO NOT PROVIDE A DB_NAME AND ORG_NAME WITHOUT CHANGING THE ALL CONNECTION STRINGS, THE APP WILL DEPLOY ANY SCHEMA CHANGES TO THE REPO YOU CLONED THIS FROM... you will ruin everything.
- if a correct DB_NAME AND ORG_NAME is passed, make sure you use a branch starting with db. when making schema changes
- cypress tests what you want it to test, populate the data beforehand, using dump and restore dump
- pr is its own database branch connected to all pr apps that are not prefixed with db, populate it with data from staging or main using restore and dump (look at pscale docs)
- if you edit the pscale bash scripts or make new ones, you must chmod the files and push to github
- delete your branches in pscale! dont get lazy 
- delete your branches in fly.io...
- delete old passwords on pscale...

# COMMON ERRORS

- used up all development branches --> delete a branch and run again

# CONNECTION STRINGS
 - can be found in the Github secrets,  and .env, the rest are automatically cycled during creation and deletion. if you change them (shouldn't need to except for local, do not forget the ssl cert!)