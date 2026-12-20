---
"@cerios/sparta-lint-rules": minor
---

Base layers for pages, screens, windows, components, steppers and asserters. Besides `*-base-client.ts`, `*-base-service.ts` and `*-base-repository.ts`, files named `*-base-page.ts`, `*-base-screen.ts`, `*-base-window.ts`, `*-base-component.ts`, `*-base-stepper.ts` and `*-base-asserter.ts` are now base layers, and so is a bare `base-page.ts` (and so on).

`architecture-boundaries`: a layer may depend on its own base, even where it may not depend on its own layer, so an asserter can now extend a base asserter. A base may not depend on its own layer or on another base of it. In everything else a base is checked as its layer, also for tests, `sparta/scenarios/` and re-exports. Isolation is unchanged: share a base between groups through the area's `common/` folder, for example `sparta/ui/common/pages/login-base-page.ts`.

`step-required`: public methods of base steppers and asserters need `@step`, like those of steppers and asserters.

A file that was already named `base-page.ts` or `*-base-page.ts` (or one of the other new names) now follows these rules. Such a file is reported if it imports its own layer, for example a `base-page.ts` that imports a page.
