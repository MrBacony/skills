---
name: angular-full-cycle-reactivity
description: Full-cycle reactivity for Angular edit flows - httpResource and httpMutation wired through a SignalStore (withResource, withMutations) into a Signal Form and back. Use when implementing or debugging a single-entity load-edit-save flow that uses, or explicitly adopts, this stack. Plain component forms and features on another state pattern keep their own conventions.
license: MIT
metadata:
  source_blog: https://www.angulararchitects.io/en/blog/full-cycle-reativity-in-angular-signal-forms-signal-store-resources-mutation-api/
  verified_against: "@angular/forms 22.3, @ngrx/signals 22.0, @ngrx-toolkit/core 22.0"
  related_skills: [angular-developer, analogjs-architecture-rules, analogjs-library-best-practices, analogjs-feature-library]
---

# Angular Full-Cycle Reactivity

One reactive loop, one direction: backend → `httpResource` → store → `linkedSignal` working copy → Signal Form → `httpMutation` → store → backend.

This is a deliberately chosen, opinionated pattern: `withResource`, `withMutations` and `httpMutation` come from the community library `@ngrx-toolkit/core` (Angular Architects), not from Angular or NgRx. Apply it where the team has chosen this stack.

## Workflow

1. **Pin the API surface.** Run `pnpm ls @angular/core @angular/forms @ngrx/signals @ngrx-toolkit/core @angular-architects/ngrx-toolkit` (or `npm ls`). Done when you know which branch applies:
   - Angular ≥ 22 and `@ngrx-toolkit/core` ≥ 22: use the code below as written.
   - `@angular-architects/ngrx-toolkit` installed: same API, import from that package (it moved to `@ngrx-toolkit/core` in v22).
   - Angular 21: Signal Forms were experimental and the binding directive was `[control]`/`[field]` depending on the minor. Read the installed `@angular/forms/signals` typings and adapt names before writing code.
   - Toolkit missing: add `@ngrx-toolkit/core` matching the installed `@ngrx/signals` major, only when adopting this pattern is part of the task.
2. **Service** (section 1): one resource factory and one mutation factory per entity. Done when both return typed `httpResource` / `httpMutation` instances.
3. **Store** (section 2): wire the factories with `withResource` and `withMutations`. Done when `onSuccess` patches `<resource>Value`.
4. **Component and template** (sections 3-4). Done when every store member the template reads is `protected`.
5. **Verify.** Done when the project build/typecheck passes, existing tests pass, and the full cycle holds: load an entity, edit it, save, and the form shows server-assigned fields (e.g. a new `id`) without a reload.

## 1. Service: factory for resource and mutation

The service owns the HTTP shape; the store consumes it.

```ts
import { httpResource } from '@angular/common/http';
import { concatOp, httpMutation, HttpMutationOptions } from '@ngrx-toolkit/core';

@Injectable({ providedIn: 'root' })
export class FlightService {
  findResourceById(id: Signal<number>) {
    return httpResource<Flight>(
      () => (id() ? { url: '/api/flight', params: { id: id() } } : undefined),
      { defaultValue: initFlight },
    );
  }

  createSaveMutation(options: Partial<HttpMutationOptions<Flight, Flight>>) {
    return httpMutation({
      ...options,
      request: (flight: Flight) => ({ url: '/api/flight', method: 'POST', body: flight }),
      operator: concatOp, // concatOp: sequential saves; switchOp: latest wins; exhaustOp: ignore while busy
    });
  }
}
```

## 2. Store: orchestration

```ts
import { patchState, signalMethod, signalStore, withMethods, withProps, withState } from '@ngrx/signals';
import { withMutations, withResource } from '@ngrx-toolkit/core';

export const FlightDetailStore = signalStore(
  withState({ filter: { id: 0 } }),
  withProps(() => ({ _flightService: inject(FlightService) })),
  withResource((store) => ({
    flight: store._flightService.findResourceById(store.filter.id),
  })),
  withMutations((store) => ({
    saveFlight: store._flightService.createSaveMutation({
      onSuccess: (flight) => patchState(store, { flightValue: flight }),
    }),
  })),
  withMethods((store) => ({
    updateFilter: signalMethod((id: number) => patchState(store, { filter: { id } })),
  })),
);
```

## 3. Component: working copy, form, submission

```ts
import { form, FormField, FormRoot, required } from '@angular/forms/signals';

@Component({
  imports: [FormRoot, FormField],
  providers: [FlightDetailStore],
  templateUrl: './flight-edit.html',
})
export class FlightEditComponent {
  protected readonly store = inject(FlightDetailStore);
  readonly id = input.required({ transform: numberAttribute });

  // Writable copy that resets whenever the store value changes; the store itself stays read-only.
  protected readonly flight = linkedSignal(() => this.store.flightValue() ?? initFlight);

  protected readonly flightForm = form(
    this.flight,
    (path) => {
      required(path.from);
      required(path.to);
      required(path.date);
    },
    {
      submission: {
        action: async (field) => {
          const result = await this.store.saveFlight(field().value());
          return result.status === 'error'
            ? { kind: 'serverError', message: 'Saving failed. Please try again.' }
            : undefined;
        },
      },
    },
  );

  constructor() {
    this.store.updateFilter(this.id); // pass the signal itself
  }
}
```

## 4. Template

```html
@if (store.flightIsLoading()) {
  <p>Loading…</p>
} @else {
  <form [formRoot]="flightForm">
    <input id="flight-from" [formField]="flightForm.from" />
    <input id="flight-to" [formField]="flightForm.to" />
    <input id="flight-date" type="datetime-local" [formField]="flightForm.date" />
    <button type="submit" [disabled]="flightForm().submitting()">Save</button>
    @for (error of flightForm().errors(); track error) {
      <p role="alert">{{ error.message }}</p>
    }
  </form>
}
```

`[formRoot]` sets `novalidate`, blocks the native submit, and runs `submission.action` once the form is valid; returned errors land on the form (or on the field named by `fieldTree`).

## Gotchas

Facts no config file tells you. Check each one against the code you write.

| Rule | Why |
|---|---|
| The resource request function returns `undefined` to stay idle | `undefined` is the skip signal; any other value fires a request |
| `httpResource` gets a `defaultValue`, and the `linkedSignal` falls back with `?? initFlight` | `withResource` defaults to `errorHandling: 'undefined value'`, so `<name>Value` turns `undefined` on HTTP errors and the form needs a model at all times |
| Store names are generated and fixed | Resource: `<name>Value`, `<name>IsLoading`, `<name>Error`, `<name>Status`, `<name>HasValue`, `_<name>Reload`. Mutation: method `<name>(params)` plus `<name>IsPending`, `<name>Status`, `<name>Error` |
| Branch on the awaited `MutationResult`: `success` (`value`), `error` (`error`), `aborted` | `aborted` happens only under `switchOp`/`exhaustOp` and never appears in `<name>Status`, which knows only `idle`/`pending`/`error`/`success` |
| Map known backend validation errors to fields via `fieldTree`; show a fixed message for everything else | `result.error` is the raw `HttpErrorResponse`; `String(error)` renders `[object Object]` |
| Provide the store on the edit component or its route (`providers: [FlightDetailStore]`) | Each edit view gets its own filter and working state, discarded on leave; a root store shares one filter across every open edit view |
| `onSuccess` patches `<resource>Value` | Resets the `linkedSignal`, so the form picks up server-assigned fields |
| Hand the input signal to `signalMethod` (`updateFilter(this.id)`) | Reading `this.id()` in the constructor throws NG0950; the signal keeps the filter in sync with route changes |
| The flattening operator lives on `httpMutation` | Concurrency belongs to the request shape; `withMutations` only wires. Default is `concatOp` |
| Service stays the factory, store stays the orchestrator | `httpResource` inlined in the store couples state to URL shape and blocks reuse |

## Prefer in new flows

Existing `rxMethod` flows are standard NgRx; migrate them only when the task asks for it.

- `withState({ isLoading, error, data })` + `rxMethod` + manual `patchState` per load/save → `withResource` + `withMutations`.
- A `signal<T>()` working copy resynced by `effect()` after each load → `linkedSignal` from `<resource>Value`.
- A `(ngSubmit)` handler calling `submit()` manually → `submission` option on `form()` plus `[formRoot]`.
- A read-only display form next to a separate edit form → one form on the `linkedSignal` copy.

## Lighter patterns

- **Read-only views** (lists, dashboards): `httpResource` in a thin service; skip the store.
- **One-off forms with no shared state** (login, contact): component-local `form()` with a `submission` action calling the service directly.
- **Optimistic updates**: `patchState` before the call, reconcile in `onError`; the `onSuccess → linkedSignal` reload adds nothing.
- **Cross-feature aggregation**: an orchestrating store above the feature stores; a feature store sees only its own resources.
