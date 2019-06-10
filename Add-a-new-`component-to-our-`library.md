Next, we will expand our `library` by adding a new `component` and showcase it in `lsg`

## Generate a new library component (**SHA**: [**33c5f19**9](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/33c5f1995a2db0357e447d56a6eaa5c54eea5ca40))
Use the`ng` `--project` flag to generate the component in the `library` project:
````bash
ng generate component cool --project=library

# build the library
ng build library

# Test the library
ng test library --watch=false
````
NOTES: 
* `ng` added a new folder, `cool` to the `project/library/src/lib` folder;
* There no mechanism to test a single component;

Also, notice that ng ensured our component was added to the library’s module descriptor. The LibraryModule should now look like this:
````typescript
import { NgModule } from '@angular/core';

import { LibraryComponent } from ‘./library.component';
import { CoolComponent } from './cool/cool.component';

@NgModule({
    imports: [
    ],
    declarations: [
        LibraryComponent,
        CoolComponent
    ],
    exports: [
        LibraryComponent
    ]
})
export class LibraryModule { }
````
`projects\library\src\lib\library.module.ts`

## Export the component for consumption (**SHA**: [**4ac6dc3**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/4ac6dc368fd99f7c85e284bc2047a8e57029077c))
Add the CoolComponent to the library module’s exports array; this prevents a template parse error: “ngl-cool" is not a known element when including the component in the living-style-guide. Our library.module.ts should now look like this:
````typescript
import { NgModule } from '@angular/core';

import { LibraryComponent } from ‘./library.component';
import { CoolComponent } from './cool/cool.component';

@NgModule({
    imports: [
    ],
    declarations: [
        LibraryComponent,
        CoolComponent
    ],
    exports: [
        LibraryComponent,
        CoolComponent
    ]
})
export class LibraryModule { }
````
`projects\library\src\lib\library.module.ts`

## Add the newly created component to the library API (**SHA**: [**a99ec54**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/a99ec54b67ce2478ad32d49356d8f01a64d9c7c8))
Library projects have an entry file that defines their public API; export the CoolComponent to tell ng-packagr to expose its component class to the users of the library. Our public-api.ts should now look like this:
````typescript
export * from './lib/sparklines-lib.service';
export * from './lib/sparklines-lib.component';
export * from './lib/sparklines-lib.module';
export * from './lib/cool/cool.component';
````
`projects/library/src/public-api.ts`

 his might appear a bit redundant since the component was already added to the exports in the module. Although it is true that the <ngl-cool></ngl-cool> element is usable in the LSG application’s template even without adding it to the entry file, the CoolComponent class itself won’t be exported, and the ng serve command will fail with a Module has no exported member CoolComponent error.

So the rule for components is:
* Using export makes the element visible.
* Adding it to the entry file makes the class visible.

## Use the new component in our test application (**SHA**: [**2bb79bb**](https://github.com/RodrigoMattosoSilveira/ng-workspace/commit/2bb79bb334d6e9d811340104f09217ba6fbd470e))
Add the element <ngl-cool></rms-line> as the last line of the app.component.html file. Your app.component.html should now look like this:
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
<h1><rms-library></rms-library></h1>
<h1><ngl-library></ngl-library></h1>
<h1><ngl-cool></ngl-cool></h1>

````
`projects/living-style-guide/src/app/app.component.html`

Notice that the first attempt will fail, since the `library` has not been rebuilt to integrate the last changes to public-api.ts. Simply run `ng build library` and you will see the new component showing:

![lsg configured with new component](https://github.com/RodrigoMattosoSilveira/ng-workspace/blob/master/projects/living-style-guide/src/assets/lsg-cool-works.png)

