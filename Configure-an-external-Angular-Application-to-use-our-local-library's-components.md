## Pack the library (**SHA**: [**09e52cd**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/09e52cd0920b606678be72e0e75fe7ac4f7c42b6))

Packaging our `library` means taking the generated distribution files and creating a single `tgz` file that we can share either manually or on npm; we will use a mechanism to install a local library, leaving the `publish to npm` step for a subsequence section further ahead in the document.

We use NPM helper scripts simplify the typing required to pack the library!
````json
...
"scripts": {
  ...
  "build_lib": "ng build library",
  "pack_lib": "cd dist/library && npm pack",
  "build_pack": "npm run build_lib && npm run pack_lib"
},
...
````
`~/projects/ng-workspace/package.json`

There is nothing much to this other than writing and using the scripts. Our package script does two things:
* Builds our `library` to the directory: `dist/library`;
* Uses `npm pack` to create our `library` as an `npm package` in that directory: `library-0.0.1.tgz`
````bash
$ npm run build_pack
> ng-workspace@0.0.0 build_pack /Users/rodrigosilveira/projects/ng-workspace
> npm run build_lib && npm run pack_lib

> ng-workspace@0.0.0 build_lib /Users/rodrigosilveira/projects/ng-workspace
> ng build library

Building Angular Package
Building entry point 'library'
Compiling TypeScript sources through ngc
Bundling to FESM2015
Bundling to FESM5
Bundling to UMD
Minifying UMD bundle
Copying declaration files
Writing package metadata
Removing scripts section in package.json as it's considered a potential security vulnerability.
Built library
Built Angular Package!
 - from: /Users/rodrigosilveira/projects/ng-workspace/projects/library
 - to:   /Users/rodrigosilveira/projects/ng-workspace/dist/library

> ng-workspace@0.0.0 pack_lib /Users/rodrigosilveira/projects/ng-workspace
> cd dist/library && npm pack

npm notice
npm notice 📦  library@0.0.1
npm notice === Tarball Contents ===
npm notice 512B  package.json
npm notice 78B   library.d.ts
npm notice 1.8kB library.metadata.json
npm notice 161B  public-api.d.ts
npm notice 995B  README.md
npm notice 4.1kB bundles/library.umd.js
npm notice 1.9kB bundles/library.umd.js.map
npm notice 1.2kB bundles/library.umd.min.js
npm notice 1.9kB bundles/library.umd.min.js.map
npm notice 1.4kB esm2015/lib/cool/cool.component.js
npm notice 1.4kB esm2015/lib/library.component.js
npm notice 1.6kB esm2015/lib/library.module.js
npm notice 1.3kB esm2015/lib/library.service.js
npm notice 680B  esm2015/library.js
npm notice 1.1kB esm2015/public-api.js
npm notice 1.7kB esm5/lib/cool/cool.component.js
npm notice 1.7kB esm5/lib/library.component.js
npm notice 1.8kB esm5/lib/library.module.js
npm notice 1.5kB esm5/lib/library.service.js
npm notice 680B  esm5/library.js
npm notice 1.1kB esm5/public-api.js
npm notice 2.6kB fesm2015/library.js
npm notice 1.8kB fesm2015/library.js.map
npm notice 3.2kB fesm5/library.js
npm notice 1.8kB fesm5/library.js.map
npm notice 138B  lib/cool/cool.component.d.ts
npm notice 141B  lib/library.component.d.ts
npm notice 39B   lib/library.module.d.ts
npm notice 59B   lib/library.service.d.ts
npm notice === Tarball Details ===
npm notice name:          library
npm notice version:       0.0.1
npm notice filename:      library-0.0.1.tgz
npm notice package size:  7.5 kB
npm notice unpacked size: 38.3 kB
npm notice shasum:        ed8aec6bedf4cdff761c0eeca29cc663f9226c75
npm notice integrity:     sha512-QoaEuZRr1axty[...]zHJ158h+fFg0Q==
npm notice total files:   29
npm notice
library-0.0.1.tgz
````

## Create a public GitHub repository for the `application`
Create an empty GitHub repository, I called it ng-workspace-helper, including:
* NO .gitignore;
* NO License;
* NO README; 

## Create an external application
Navigate to a folder outside the `workspace`; its parent directory, `~/projects` in my case, is a good choice. Then use `ng new workspace` as a sibling to our existing ~/projects/ng-workspace workspace
````bash
cd ~/projects
ng new ng-workspace-helper
````

## Push the workspace to the repository (**SHA**: [**988843c**](https://github.com/RodrigoMattosoSilveira/ng-workspace-helper/commit/988843c81f80e4db9d0c49144553e08d7454b480))
Navigate to the `~/projects/ng-workspace-helper` and link it to your repository;
````bash
cd ~/projects/ng-workspace-helper
git remote add origin git@github.com:RodrigoMattosoSilveira/ng-workspace-helper.git
git push -u origin master
````
## Change landing page (**SHA**: [**55f25bf**](https://github.com/RodrigoMattosoSilveira/ng-workspace-helper/commit/55f25bf3aa89697179a8214936fd73f06b3fb022))
Refactor ng-workspace-helper landing page to be different than the LSG application
````html
<div style="text-align:center">
  <h1>
    Welcome to {{ title }}!
  </h1>
</div>
````
`~/projects/ng-workspace-helper/src/app/app.component.html`

![Helper application landing page](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/application-bare.png)

## Install the library (**SHA**: [**a492753**](https://github.com/RodrigoMattosoSilveira/ng-workspace-helper/commit/a4927537996bb2c4c36c618da24feff70cd50d03))
In order to use the `library` in our `helper application`, we use `npm install`, and then save the updated package.json file.
````bash
npm install ~/projects/ng-workspace/dist/library/library-0.0.1.tgz
````

Also, if you look in the `node_modules directory`, you will see a `library` directory for the `library`.
````json
  "dependencies": {
    "...,
    "library": "file:../ng-workspace/dist/library/library-0.0.1.tgz",
    ...
  },
...
````
`~/projects/ng-workspace-helper/package.json`

> Previously we could can just npm install the library’s dist directory instead of the package. This does not work anymore, leading to strange errors about 3rd party imports.

Import the library (**SHA**: [**be3551ea**](https://github.com/RodrigoMattosoSilveira/ng-workspace-helper/commit/be3551eaff3fdedcbde6c75cd9fa983ec049fca8))
````typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { LibraryModule } from 'library';

import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    LibraryModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
````
`~/projects/ng-workspace-helper/src/app/app.module.ts`

Configure the helper application to use the library component (**SHA**: [**92d3b4a7**](https://github.com/RodrigoMattosoSilveira/ng-workspace-helper/commit/92d3b4a7bb5d04a8abb94a8e58144ffdd609e155))
And now just like we did in the LSG we can use the ngl-cool component, as seen on loc #6:
```html
<div style="text-align:center">
  <h1>
    Welcome to {{ title }}!
  </h1>
</div>
<h1 style="text-align:center"><ngl-cool></ngl-cool></h1>
````
`~/projects/ng-workspace-helper/src/app/app.component.html`

![Helper application landing page w/ cool component](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/application-cool.png)