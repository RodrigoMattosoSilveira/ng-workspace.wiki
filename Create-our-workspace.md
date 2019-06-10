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
Notice how ng angular.json,  has been updated to describe the projects.library; refer to  [Angular Workspace Configuration](https://angular.io/guide/workspace-config#angular-workspace-configuration) for a detailed description of the root, sourceRoot, projectType, prefix, and architect attributes. 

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
I named it `living-style-guide`; as a bonus, we also get a `living-style-guide-tester-e2e` project for end-to-end testing;

**SHA**: [**dc075a7**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/dc075a750331698bf7e71a132224616cbf82b3e4)
````bash
ng generate application living-style-guide

# Build the LSG
ng build living-style-guide

# Test the LSG (unit tests)
ng test living-style-guide

# Test the LSG (integration tests), use --port to avoid conflicts
ng e2e --port 4201

# Serve the library
ng serve living-style-guide
````
Notice how ng angular.json,  has been updated to describe the projects.living-style-guide; refer to  [Angular Workspace Configuration](https://angular.io/guide/workspace-config#angular-workspace-configuration) for a detailed description of the root, sourceRoot, projectType, prefix, and architect attributes. 

![lsg bare](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/lsg-bare.png)