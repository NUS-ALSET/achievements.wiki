**Q: What is Travis CI?**

[Firecast video](https://www.youtube.com/watch?v=QLVzozWDYAs&index=13&list=PLl-K7zZEsYLmnJ_FpMOZgyg6XcIGBu2OX):

Travis CI is a continuous integration (CI) service that help you set up your github repos to deploy to a hosting (in our cass Firebase) after a successful git push/pull request. 

Usually, with local command line tool, you can deploy to Firebase hosting with just one command: `firebase deploy` (given you are logged in locally and have access to `deploy`). But when you do continuous integration, you might not have access to the local login, so you will need a `--token` flag after the `firebase deploy` command, and the `--token` takes a `$FIREBASE_TOKEN`. The firebase token can be gotten by `firebase login:ci` in the command line, and this will take you to the browser to login and print you the Firebase Token. 

With Travis CI, it can do a build, and make sure the test pass, push to Firebase hosting etc.

To instruct Travis what to do when you push to the github repo, create a file `.travis.yml`. **`.travis.yml` is a configuration file that tells Travis everything it needs to do when you git push**.

Basically after you link your Github repo to Travis CI website, Travis CI will look for this instruction sheet travis.yml, and execute the instructions on their side.

In the `.travis.yml` file, you can specify the language to use is `node.js`, and node's version. And specify the `script` to run. 

The `install` command allows you to install things like `npm install -g firebase-tools`. 

**`after_success`** is very important, it runs if the `script` and `install` are processed successfully. 

```yml
language: node_js
node_js:
 - "8"

branches:
 only:
  - master

before_install:
- npm config set //registry.npmjs.org/:_authToken $NPM_API_KEY

install:
- npm install

script:
- npm run-script build
- npm test

before_deploy:
- ./scripts/prepare-deployment.sh

deploy:
- skip_cleanup: true
  provider: firebase
  on:
    branch: master
  token:
    secure: "$FIREBASE_SECRET"
  project: "achievements-dev"
```

`$FIREBASE_TOKEN` and `$FIREBASE_SECRET` are travis environment variable. 

Go to Travis web page, and under the Environment Variables, key in the name = FIREBASE_XXX, and the value = {token}, and `Add` to the Travis console. 

Now Travis has the instructions and the token ready, after you `git push`, travis will automatically run the travis.yml and deploy the app to Firebase (as specified). 

So summary:

**local --> Github --> Travis --> Firebase Hosting**
 
**Q: How does Travis CI select which `branch` to run**

In our `.travis.yml`, we specify the `git branch` here:
```yml
branches:
  only:
    - master
```
So only `master branch` will have the scripts in the yml file run in it.

**Q: What are the badges shown in our README.md?**

Travis CI and other services in the Github ecosystem usually provide a nice-looking badge in the form a SVG (Scalable Vector Graphics) file for people to paste in the Github pages.

For example, the Travis CI's badge for our repo can be accessed on the Travis page's image URL:
_[https://travis-ci.org/NUS-ALSET/achievements.svg?branch=master](https://travis-ci.org/NUS-ALSET/achievements.svg?branch=master)_

![Build Status](https://api.travis-ci.org/NUS-ALSET/achievements.svg?branch=master)

You can also make your own badges from this website: [http://shields.io/](http://shields.io/)

![YourBadge](https://img.shields.io/badge/ALSET-True-blue.svg)
![YourBadge2](https://img.shields.io/badge/OpenSource-social-yellow.svg)