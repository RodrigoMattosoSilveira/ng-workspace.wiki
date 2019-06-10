We will perform the following steps:
* Set up the ng-workspace repository to have GitHub pages
* Enable TravisCI to commit to the repository
* Build the .`travis.yml` file

## Configure ng-workspace repository to have GitHub pages (**SHA**: [**f9362a10**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/f9362a10702769c6722a6b0a213535e0ff0b73f2))
We will use a detached branch, gh-pages, as [recommended by GitHub](https://help.github.com/en/articles/configuring-a-publishing-source-for-github-pages):
````bash
$ cd ~/projects/ng-workspace
$ git checkout master
$ git checkout --orphan gh-pages
$ git commit -m "Used `git checkout --orphan gh-pages` to create an orphan (detached) branch to publish our page"
````

This creates the `gh-pages` `orphan branch`, used by GitHub to retrieve the content to be published. Next, Navigate to the `repository settings'` GitHub Pages section and configure it to use the `gh-pages` branch:
![Configuring GitHub Pages](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/github-pages.png)

> The `gh-pages branch` selection is not shown until we create the `gh-pages branch`.

## Enable TravisCI to commit to the repository
### Create a GitHub personal access token
It is used to enable the build engine, Travis-CI.org in our case, to deploy ng-workspace to our GitHub Pages gh-pages branch. See [here](https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line) for detailed instructions. 
> Copy and paste the generated token in a safe temporary place; you will need it when configuring the `ng-workspace` repository in `Travis-CI`:

![Set up GitHub Access Token](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/github-token.png)

### Configure Travis to build this repository
Navigate to your `Travis-CI` [repositories](https://travis-ci.org/account/repositories) page and select ng-workspace:
![Travis Repositores](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/travis-repositores.png)

Click on the button at the center bottom to see your left side rail refresh to include `ng-workspace`
![Travis Repositores](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/travis-repository.png)

Create the `Github_Token` `repository variable` and paste the saved `GitHub Personal Access Token`:
![Travis Repositores](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/travis-github-access.png)

## Build the .`travis.yml` file (**SHA**: [**4de5ce2c**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/4de5ce2c1cbe2773c1f507cff9dfd2dc7fecafe2))
The provided SHA is the last of a series needed to get it to work!:
````yml
language: node_js
node_js:
- 10.15.3
dist: trusty
sudo: required
addons:
  chrome: stable
git:
  quiet: true
  submodules: false
branches:
  only:
  - master
before_install:
- export DISPLAY=:99.0
- sh -e /etc/init.d/xvfb start
install:
- npm install -g @angular/cli@7.3.9
before_script:
- npm install
script:
- ng test living-style-guide --karmaConfig=./karma.conf.travisci.js
- ng test library --karmaConfig=./karma.conf.travisci.js
- ng e2e
- ng build living-style-guide
before_cache:
- echo "before_cache has no steps"
cache:
- npm
before_deploy:
- echo "before_deploy has no steps"
deploy:
  provider: pages
  skip_cleanup: true # set to true, otherwise Travis CI will delete all the files created during the build.
  github_token: $GITHUB_TOKEN  # Set in the settings page of your repository, as a secure variable
  keep_history: true # Optional, create incremental commit instead of doing push force, defaults to false.
  local_dir: ./dist/living-style-guide
  target_branch: gh-pages # it is the default, provided for documentation sake
  on:
    branch: master
after_deploy:
- echo "after_deploy has no steps"
after_script:
- echo "after_script has no steps"
````
`~projects//ng-workspace-helper/blob/master/.travil.yml`

## Add build badge to README (**SHA**: [**09fc684d**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/09fc684dcac962c28e08594b771fcd0897c72c77))

````text
# NgWorkspace
[![Build Status](https://travis-ci.org/RodrigoMattosoSilveira/ng-workspace.svg?branch=master)](https://travis-ci.org/RodrigoMattosoSilveira/ng-workspace)

This is a repository used to illustrate the usage of Angular Workspace, including:
- Set an Angular Workspace, `ng-workspace`;
- Set up an Angular Library, `library`;
- Set up an Angular test application, `living-style-guide`, a.ka. `lsg`;
- Use the default `library` `component` in the `lsg`;
- Create a new `library` `component` and use it in the `lsg`;
- Create a new Angular Application, `ng-workspace-helper`, outside the `ng-workspace` scope, and use the `library` `components` in it;
- Publish the `library`;
- Use the published `library` components in the helper application;
- Deploy the `living-style-guide`;
````
`~projects//ng-workspace-helper/blob/master/README.md`
