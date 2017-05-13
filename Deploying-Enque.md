# Codeship
[ ![Codeship Status for CSE112-GoldTeam/web-app](https://codeship.com/projects/9df65660-88a3-0132-d13f-02ce2f7c7d8a/status?branch=master)](https://codeship.com/projects/59497)

_used for continues integration and deployment of the app to heroku_
* setup so when a developer pushes to a branch, will run gulp automation scripts and deploy to heroku

### Pipeline for Main Application
_the pipeline that will deploy to dev and prod environments_

**Setup Commands**
* ``nvm install 0.10.25`` ``nvm use 0.10.25 `` - used to setup nodejs environment, tells heroku to use this specific version of nodejs
* ``npm install`` - used to install all required plugins from the package.json

**Testing**
* ``gulp test`` - used to run karma jasmine test from the 'test' folder

**Deployment**
_synchronized with guthub develop and master repo, will look for changes then deploy_
* Develop 
    - deploys develop branch to [http://team-fubar.herokuapp.com/](http://team-fubar.herokuapp.com/)
    - when setting up to deploy to heroku, make sure you are a collaborator (for team-fubar).  Then, add unique heroku api id from heroku. [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

* Master
    - deploys master branch to:
[http://team-fubar.herokuapp.com/](http://team-fubar.herokuapp.com/) 
    - when setting up to deploy to heroku, make sure you are a collaborator (for team-fubar).  Then, add unique heroku api id from heroku. [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

**Environment Variables**
* N/A for deployment

### Pipeline for Deployment
_the pipeline that will deploy to sandbox for deployment team to test_

**Setup Commands**
* ``nvm install 0.10.25`` ``nvm use 0.10.25 `` - used to setup nodejs environment, tells heroku to use this specific version of nodejs
* ``npm install`` - used to install all required plugins from the package.json

**Testing**
* ``gulp test`` - used to run karma jasmine test from the 'test' folder
* ``gulp build`` - used to build code into minified/ uglified code [WIP]


**Environment Variables**
* N/A for deployment

# Heroku

_where the application is hosted_

###Currently Setup Heroku environments:

**master**
* the environment for the production ready code
* the production ready code comes from a collection on branches once the team leads feel ready

**dev**
* the environment currently in development
* this code has been confirmed by the team leads and where QA will do basic testing before being pushed to production

### Addons

**Mongolab**
* used to store mongo db

