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