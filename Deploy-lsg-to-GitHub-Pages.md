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



