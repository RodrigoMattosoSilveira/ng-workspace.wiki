## Used published package (**SHA**: [**600c36a5**](https://github.com/RodrigoMattosoSilveira/ng-workspace-helper/commit/600c36a524e02849e326ab42791ff1d2a9cf5207))
We will use the ng-workspace-helper application, the same used to showcase the local package. This is quite simple:

### Uninstall the local library
````bash
$ cd ~/projects/ng-workspace-helper
$ npm uninstall library
removed 1 package and audited 42617 packages in 7.667s
found 0 vulnerabilities
````
### Install the new library
````bash
$ npm install ng-workspace-library
+ ng-workspace-library@0.0.1
added 1 package and audited 42619 packages in 7.07s
found 0 vulnerabilities
````

### Refactor the library name
````typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { LibraryModule } from 'ng-workspace-library'; // <-- used published name instead of local name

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

![Helper application landing page w/ published cool component](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/application-published.png)