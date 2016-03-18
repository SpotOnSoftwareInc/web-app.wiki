# Codeship
[ ![Codeship Status for SpotOnSoftwareInc/web-app](https://codeship.com/projects/97ec4c00-ca30-0133-c63f-4ae02f6b2f24/status?branch=develop)](https://codeship.com/projects/139886)

_used for continues integration and deployment of the app to heroku_
* setup so when a developer pushes to a branch, will run gulp automation scripts and deploy to heroku

### Pipeline for Main Application
_the pipeline that will deploy to dev and prod environments_

**Setup Commands**
* Install MongoDB
* Install Node.js
* Install Imagemagick
* ``npm install`` - used to install all required plugins from the package.json
* ``npm install --global gulp``
* ``npm install mongodb@~1.4 --save``
 
**Testing**
* ``gulp``

**Deployment**
_synchronized with guthub develop and master repo, will look for changes then deploy_

* Develop
    - deploys develop branch to: [https://spotonsoftware-gold.herokuapp.com](https://spotonsoftware-gold.herokuapp.com)
    - when setting up to deploy to heroku, make sure you are a collaborator (for robobetty and ireceptionist).  Then, add unique heroku api id from heroku. [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

**Environment Variables**
* N/A for deployment

### Pipeline for Deployment
_the pipeline that will deploy to sandbox for deployment team to test_

**Setup Commands**
* Install MongoDB
* Install Node.js
* Install Imagemagick
* ``npm install`` - used to install all required plugins from the package.json
* ``npm install --global gulp``
* ``npm install mongodb@~1.4 --save``

**Testing**
* ``gulp``

**Deployment**
_synchronized with guthub develop and master repo, will look for changes then deploy_
* Develop 
    - deploys develop branch to: [https://spotonsoftware-gold.herokuapp.com](https://spotonsoftware-gold.herokuapp.com)
    - when setting up to deploy to heroku, make sure you are a collaborator.  Then, add unique heroku api id from heroku. [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

**Environment Variables**
* N/A for deployment

# Heroku

_where the application is hosted_

###Currently Setup Heroku environments:

**spotonsoftware-gold**

### Addons

**Mongolab**
* used to store mongo db

**Cloudinary**

**Keen IO**
