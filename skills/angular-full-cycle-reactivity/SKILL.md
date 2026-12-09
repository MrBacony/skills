---
name: angular-full-cycle-reactivity
description: Implement or debug a single-resource edit flow already using or explicitly adopting Signal Forms, httpResource, SignalStore, and withMutations. Skip ordinary form changes and features using another established state pattern.
license: MIT
metadata:
  source_blog: https://www.angulararchitects.io/en/blog/full-cycle-reativity-in-angular-signal-forms-signal-store-resources-mutation-api/
  related_skills: [angular-developer, analogjs-architecture-rules, analogjs-library-best-practices, analogjs-feature-library]
---

# Angular Full-Cycle Reactivity

One reactive loop: backend → resource → store → signal form → mutation → store. Four pillars, four APIs, one direction of data flow.

## 1. The pattern

### 1.1 Service — factory for resource + mutation

The service owns the HTTP shape. The store consumes it.

```ts
@Injectable({ providedIn: 'root' })
export class FlightService {
  findResourceById(id: Signal<number>) {
    return httpResource<Flight>(
      () => !id() ? undefined : { url: '/api/flight', params: { id: id() } },
      { defaultValue: initFlight },  // ponytail: Null Object so form() has a model before the first response
    );
  }

  createSaveMutation(options: Partial<HttpMutationOptions<Flight, Flight>>) {
    return httpMutation({
      ...options,
      request: (flight) => ({ url: '/api/flight', method: 'POST', body: flight }),
      operator: concatOp,  // ponytail: default — sequential; switch for "latest wins", exhaust for "ignore while busy"
    });
  }
}
```

### 1.2 Store — wires service into reactive features

```ts
export const FlightDetailStore = signalStore(
  { providedIn: 'root' },
  withState({ filter: { id: 0 } }),

  withProps(() => ({
    _flightService: inject(FlightService),
    _snackBar: inject(MatSnackBar),
  })),

  withResource((store) => ({
    flight: store._flightService.findResourceById(store.filter.id),
  })),

  withMutations((store) => ({
    saveFlight: store._flightService.createSaveMutation({
      onSuccess(flight: Flight) { patchState(store, { flightValue: flight }); },
      onError(error: unknown) { console.error(error); },
    }),
  })),

  withMethods((store) => ({
    updateFilter: signalMethod((id: number) => {  // ponytail: signalMethod accepts T | Signal<T> | Observable<T>
      if (id !== store.filter.id()) patchState(store, { filter: { id } });
    }),
  })),
);
```

`withResource` exposes fixed signals per resource: `<name>Value`, `<name>IsLoading`, `<name>Error`. Same for `withMutations`: `<name>IsPending`, `<name>Error`, `<name>IsSuccess`. Names are not aliasable.

### 1.3 Component — working copy + form + submit

```ts
export class FlightEditComponent {
  private store = inject(FlightDetailStore);
  id = input.required({ transform: numberAttribute });

  // ponytail: linkedSignal = computed with writeback; store stays read-only, form mutates the copy
  flight = linkedSignal(() => normalize(this.store.flightValue()));

  flightForm = form(this.flight, (schema) => {
    required(schema.from);
    required(schema.to);
    required(schema.date);
  });

  constructor() { this.store.updateFilter(this.id); }

  save(): void {
    submit(this.flightForm, async (form) => {
      const result = await this.store.saveFlight(form().value());
      if (result.status === 'error') return { kind: 'processing_error', error: result.error };
      return null;
    });
  }
}
```

### 1.4 Template — bind via `[control]`

```html
@if (flightForm.id().value() !== 0) {
  <form (ngSubmit)="save()">
    <input [control]="flightForm.from" id="flight-from" />
    <input [control]="flightForm.to" id="flight-to" />
    <input [control]="flightForm.date" id="flight-date" type="datetime-local" />
    <button type="submit" [disabled]="store.saveFlightIsPending()">Save</button>
    @if (store.saveFlightError(); as e) { <pre>{{ e | json }}</pre> }
  </form>
}
```

## 2. Rules

| # | Rule | Why |
|---|------|-----|
| 1 | Return `undefined` from the resource URL fn to defer | `null` and `""` re-fire with garbage; `undefined` is the documented skip signal |
| 2 | Always pass `defaultValue` to `httpResource` | `form()` and template bindings crash on `undefined`; Null Object keeps the UI alive |
| 3 | Mutation has **four** states, not three | `pending` · `error` · `success` · **`aborted`** (switch/exhaust dropped the call) |
| 4 | `onSuccess` patches `<name>Value` | Refreshes the `linkedSignal` source so the form reloads server-assigned fields (e.g. `id`) |
| 5 | `signalMethod` for filter/event setters | Lets callers pass `T`, `Signal<T>`, or `Observable<T>` interchangeably |
| 6 | Operator lives on `httpMutation`, not `withMutations` | `withMutations` is a wiring feature; concurrency is a request-shape concern |
| 7 | Service stays the factory, store stays the orchestrator | Inlining `httpResource` into the store couples state mgmt to URL shape and blocks reuse |

## 3. What this replaces (anti-patterns)

- `withState({ isLoading, error, data })` + `rxMethod` + manual `patchState` for every load/save.
- Component holds a plain `signal<T>()` as working copy and resyncs it via `effect()` after every load.
- `httpResource` URL returns `null` or `""` to "skip" the call.
- Two separate forms (one read-only display, one edit modal) because the read path can't be mutated.

If you find yourself writing `isLoading`/`error`/`data` triplet flags, you don't need this pattern — `withResource` already gives you those.

## 4. When NOT to use

- **Read-only views** (list pages, dashboards): `httpResource` + a thin service, skip the SignalStore.
- **One-off forms with no shared state** (login, contact): a component-local `form()` is enough; no store, no mutation feature.
- **Optimistic updates without server echo**: the `onSuccess → patchState → linkedSignal` reload path is overhead; use `patchState` directly and reconcile later.
- **Cross-feature aggregations**: a single store can't subscribe to another store's resource; reach for a higher-level orchestration store, or a query layer.

## 5. Verification

This pattern relies on three experimental/preview APIs — verify on the installed Angular version before adopting:

```bash
pnpm ls @angular/core @angular/forms @ngrx/signals @angular-architects/ngrx-toolkit
```

- `httpResource`: stable in Angular 21.x.
- Check the installed `form` / `submit` API status and signatures before adopting; document a concrete compatibility limitation when one exists.
- Use the installed `@angular-architects/ngrx-toolkit` version. Add a compatible dependency only when adopting this pattern is in scope; do not upgrade to latest as a skill startup step.
