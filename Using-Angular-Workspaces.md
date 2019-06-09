Introduction

In this article, I walk through the details of creating an `Agular Workspace` consisting of an `Angular Web Component Library`, and an `Angular Application` used to validate the `Angular Web Component Library's` components. For simplicity sake, I’ll use:
* `workspace` when referring to an `Angular Workspace`;
* `library` when referring to an `Angular Web Libray`;
* `lsg`, a.k.a living style guide, when referring to the `Angular Application` used to validate our `components`;
* `component` when referring to an `Angular Web Component`;
* `application` when referring to an `Angular Application` outside our `workspace`; 
* `ng` when referring to `Angular CLI`;

I'll cover the following topics:
* Create our `workspace`;
* Create our `library`;
* Create our `lsg`;
* Configure our `lsg` to use the standard `library` component;
* Add a new `component to our `library`;
* Configure our `lsg` to use the newly added `library` component;
* Configure an external `Angular Application` to use our local `library's` components;
* Publish the library
* Configure an `application` to use the published `library's` components;
* Deploy `lsg` to GitHub Pages

