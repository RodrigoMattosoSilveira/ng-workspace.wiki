# Introduction

In this article, I walk through the details of creating an `Agular Workspace` consisting of an `Angular Web Component Library`, and an `Angular Application` used to validate the `Angular Web Component Library's` components. For simplicity sake, I’ll use:
* `workspace` when referring to an `Angular Workspace`;
* `library` when referring to an `Angular Web Libray`;
* `lsg`, a.k.a living style guide, when referring to the `Angular Application` used to validate our `components`;
* `component` when referring to an `Angular Web Component`;
* `application` when referring to an `Angular Application` outside our `workspace`;
* `repository` when referring to the GitHub repository hosting the `workspace`;
* `ng` when referring to `Angular CLI`;

I'll cover the following topics:
* [Create our `workspace`](https://github.com/RodrigoMattosoSilveira/ng-workspace/wiki/Create-our-workspace);
* Create our `library`;
* Create our `lsg`;
* Configure our `lsg` to use the standard `library` component;
* Add a new `component to our `library`;
* Configure our `lsg` to use the newly added `library` component;
* Configure an external `Angular Application` to use our local `library's` components;
* Publish the library;
* Configure an `application` to use the published `library's` components;
* Deploy `lsg` to GitHub Pages;

# Create our workspace
This amounts to creating a GitHub repository, ng-workspace, creating the workspace with its `library` and `lsg`, and pushing each to the `repository`.
## Create a public GitHub repository
Create an empty GitHub repository, I called it ng-workspace, including:
* NO .gitignore;
* NO License;
* NO README; 
![New GitHub repository](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/new_github_repository.png)

## Create a workspace
It will consist of our `lsg` and `library`. The `lsg` is the default `Angular Tour of Heroes` application we all know and love; we will use it to validate our `components`. The `library` is the place where we will house our `components`; `ng` creates the `library` with a default `component`.

Navigate to your projects folder, mine is `~/projects`, and create our `workspace` in the ~/projects/ng-workspace folder:
````bash
cd ~/projects
ng new ng-workspace --create-application=false

#use Router and CSS defaults.
````
Navigate to the ~/projects/ng-workspace, and observe the following file structure:
````bash
.git
node_modules

.editorconfig
.gitignore
angular.json
package-lock.json
package.json
README.md
tsconfig.json
tslint.json
```` 
Notice the `angular.jsonfile` in the project’s root folder; it provides workspace-wide and project-specific configuration defaults for build and development tools provided by `ng`. Path values given in the configuration are relative to the `root workspace` folder. See the [Angular Workspace Configuration](https://angular.io/guide/workspace-config#angular-workspace-configuration) its technical specification and usage.

Push the workspace to the repository (**SHA**: [**5737398**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/5737e98f694686eaaae9c220ffefc5249ad8f188)) 
````bash
cd ng-workspace
git remote add origin https://github.com/RodrigoMattosoSilveira/ng-workspace.git
git push -u origin master
````

## Create our library
I named it `library` and used `ngl` as a prefix ((**SHA**: [**ddef33e**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/ddef33e698ad1df6a81015d004b82b0db3d2dadc))
````bash
ng generate library library --prefix=ngl

# build the library
ng build library

# Test the library
ng test library
````

## Create our lsg
# Configure our `lsg` to use the standard `library` component
# Add a new `component to our `library`
# Configure our `lsg` to use the newly added `library` component
# Configure an external `Angular Application` to use our local `library's` components
# Publish the library
# Configure an `application` to use the published `library's` components
# Deploy `lsg` to GitHub Pages

https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/new_github_repository.png