`Libraries` arse built to be used in multiple applications. Let's use our default library component, `ngl-library`, in our`lsg` application. This is done by importing the `library module` into `lsg` and showing it's default component the `lsg` main page.

## Import the library module (**SHA**: [**7d01b03**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/7d01b03f0d30a495e570ab599bf3eda44821dd370)
Add the `LibraryModule` to the `imports` array;

````typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { AppComponent } from './app.component';
import { LibraryModule } from 'library';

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
`projects/living-style-guide/src/app/app.module.ts; `


## Display the default library component (**SHA**: [**759217b**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/759217b6eb2869cbe66ad0e8366999c22a70b207))
````html
<!--The content below is only a placeholder and can be replaced.-->
<div style="text-align:center">
  <h1>
    Welcome to {{ title }}!
  </h1>
  <img width="300" alt="Angular Logo" src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNTAgMjUwIj4KICAgIDxwYXRoIGZpbGw9IiNERDAwMzEiIGQ9Ik0xMjUgMzBMMzEuOSA2My4ybDE0LjIgMTIzLjFMMTI1IDIzMGw3OC45LTQzLjcgMTQuMi0xMjMuMXoiIC8+CiAgICA8cGF0aCBmaWxsPSIjQzMwMDJGIiBkPSJNMTI1IDMwdjIyLjItLjFWMjMwbDc4LjktNDMuNyAxNC4yLTEyMy4xTDEyNSAzMHoiIC8+CiAgICA8cGF0aCAgZmlsbD0iI0ZGRkZGRiIgZD0iTTEyNSA1Mi4xTDY2LjggMTgyLjZoMjEuN2wxMS43LTI5LjJoNDkuNGwxMS43IDI5LjJIMTgzTDEyNSA1Mi4xem0xNyA4My4zaC0zNGwxNy00MC45IDE3IDQwLjl6IiAvPgogIDwvc3ZnPg==">
</div>
<h2>Here are some links to help you start: </h2>
<ul>
  <li>
    <h2><a target="_blank" rel="noopener" href="https://angular.io/tutorial">Tour of Heroes</a></h2>
  </li>
  <li>
    <h2><a target="_blank" rel="noopener" href="https://angular.io/cli">CLI Documentation</a></h2>
  </li>
  <li>
    <h2><a target="_blank" rel="noopener" href="https://blog.angular.io/">Angular blog</a></h2>
  </li>
</ul>
<h1><ngl-library></ngl-library></h1>
````
`projects/living-style-guide/src/app/app.component.html`

## Serve lsg
If you left LSG running, the two steps are not required.
````bash
ng build living-style-guide
ng serve
````

![lsg using standard component](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/lsg-library-works.png)