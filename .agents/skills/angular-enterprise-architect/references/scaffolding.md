# Angular scaffolding and file layout

Follow the approved application plan and the existing workspace when they define locations. This example shows the responsibility split for a standalone workspace.

```text
src/
├── environments/
│   ├── environment.ts
│   ├── environment.development.ts
│   └── environment.prod.ts
└── app/
    ├── core/
    │   ├── guards/
    │   ├── interceptors/
    │   ├── services/
    │   └── constants/
    ├── shared/
    │   ├── components/
    │   ├── directives/
    │   ├── pipes/
    │   └── models/
    ├── layout/
    │   ├── header/
    │   ├── footer/
    │   ├── sidebar/
    │   └── main-layout/
    └── features/
        └── <feature-name>/
            ├── components/
            ├── pages/
            ├── services/
            ├── models/
            └── <feature>.routes.ts
```

- Generate feature-specific pages, components, services, models, and routes in the owning feature. Place reusable domain-neutral UI in `shared` and singleton infrastructure in `core`.
- Use the workspace's installed Angular CLI and schematic defaults. For a new page in a workspace using the repository's four-file convention, an example is:

```bash
ng g c features/<feature>/pages/<page> --standalone --change-detection=OnPush --style=scss --inline-template=false --inline-style=false --skip-tests=false
```

- Use the same component options in `components/`, `shared/components/`, or `layout/` when those locations own the component. Check that the generated file names follow the project convention.
- Generate guards and interceptors as functional units and directives and pipes as standalone units. Keep colocated specs for executable units. Type-only models need no scaffolded spec.
- Reserve `.component.ts` for metadata and presentation orchestration, `.component.html` for markup and control flow, `.component.scss` for scoped styling, and `.component.spec.ts` for behavior and rendering checks.
- Keep feature-specific providers at the route level when they need only the feature's lifetime. Use a resolver when the route must wait for data. Prefer a screen-owned loading and retry state when the UX permits it.
