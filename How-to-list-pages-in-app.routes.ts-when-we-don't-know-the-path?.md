## 31/03/2025

> Learned how to dynamically create routes for pages that will be pushed from the database.
> Used it for category pages.

In the app.component.ts file, I used the Router service and the Ng OnInit Hook.

`ngOnInit(): void {
    const dynamicRoutes = this.mockCategoryService
      .getCategories()
      .map((category) => ({
        path: category.path,
        component: EditorialSelectionComponent,
        data: { category: category },
      }));
    this.router.resetConfig([...this.router.config, ...dynamicRoutes]);
  }
`

This allows to fetch categories from the database, then to create routes for each of them and and add those routes to the app.route.ts file.