---
"@cerios/sparta-lint-rules": minor
---

`architecture-boundaries`: a layer may no longer depend on its own layer, from its own group or from its area's `common/`. Before this, only clients, services, asserters and the database layers were held to that. Now these are reported as well:

- a stepper that imports another stepper (api, database, ui, mobile and desktop);
- a group scenario that imports another group scenario (every area);
- a page, screen or window that imports another page, screen or window;
- a repository that imports another repository.

Combine steppers in a scenario, and group scenarios in `sparta/scenarios/`. Share code within a layer through a base layer (`*-base-stepper.ts`, `*-base-page.ts`, …), which a layer may still extend. Components may still use other components, so nested components keep working.

An `index.ts` barrel in any layer folder may now import and re-export its own layer, not just one in `builders/` or `directors/`. A barrel in `steppers/` keeps working, and barrels in `clients/`, `services/` and `asserters/`, which were reported before, now pass. Importing through a barrel is still checked as importing the barrel's layer, so a stepper that imports `../steppers` is reported.

A project that already imports its own layer in one of these places now gets errors from this rule.
