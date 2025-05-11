# Create Atom

Use an atom to keep a state.

## Create your first Atom

```ts
import { atom } from 'nrgy';

// Create Atom
const counter = atom<number>(1);

// Getting a value
console.log(counter()); // 1

// Set a new value
counter.set(2);
console.log(counter()); // 2

// Update the current value
counter.update((prev) => prev + 1);
console.log(counter()); // 3
```

## Add reactive computations

Two rules for computations:

1. Functions for reactive computations must be pure functions: it must do not
   call any side effect or modify a state outside.
2. Reactive function might be called several times to detect changes.

```ts
import { atom, compute } from 'nrgy';

const counter = atom<number>(1);

// Create derived computation
const doubled = compute(() => counter() * 2);
const formula = compute(() => counter() + doubled());

console.log(formula()); // 3

// Update
counter.set(2);
console.log(formula()); // 6
```


# Create Effect

Use effect to subscribe on atom changes. This is the place to perform side
effects. The effect is called once per a state change.

## Subscribe on Atom

By default, the effect is asynchronous - it is called in the next microtask
after a state change.

```ts
import { atom, effect } from 'nrgy';

const counter = atom<number>(1);

// Subscribe in asynchronous mode
effect(counter, (value) => console.log(value));

counter.set(2);

setTimeout(() => counter.set(3), 100);

// Console output after some time:
// 2
// 3
```

## Subscribe in synchronous mode

It is possible to make synchronous subscription - the effect will be invoked
during updating an atom.

```ts
import { atom, syncEffect } from 'nrgy';

const counter = atom<number>(1);

// Subscribe
syncEffect(counter, (value) => console.log(value));
// Console: 1

counter.set(2);
// Console: 2

setTimeout(() => {
  counter.set(3);
  // Console: 3
}, 100);
```


# Create Signal

Signal works similar to Atom but it does not keep a state. Signal allows to use
"publisher-consumer" or "event emitter" pattern.

## Create your first Signal

```ts
import { effect, signal } from 'nrgy';

const onValue = signal<number>();

// Subscribe in asynchronous mode
effect(onValue, (value) => console.log(`listener1: ${value}`));
effect(onValue, (value) => console.log(`listener2: ${value}`));

// Emit an event
onValue(2);

// Console output after some time:
// listener1: 2
// listener2: 2
```


# Using Scope

The scope tracks subscriptions and resources and allow to destroy them when they
are not needed.

```ts
import { scope } from 'nrgy';
import { Subject } from 'rxjs';

// Create the scope
const scope = createScope();

// Use built-in helpers for core components
const counter = scope.atom<number>(1);
const onValue = scope.signal<number>();
scope.effect(counter, onValue);
scope.effect(onValue, (value) => console.log(value));

// Register some destroyable resource
const someRxObservable = new Subject();
scope.add(
  someRxObservable.subscribe(() => {
    console.log();
  }),
);

// Register a callback to be called on scope destruction
scope.onDestroy(() => console.log('The scope is destroyed'));

// Destroy the scope
scope.destroy();
```
