# @stagas/deferred

A deferred promise utility.

## Install

```sh
npm install @stagas/deferred
```

## Usage

```ts
import { Deferred } from '@stagas/deferred'

const deferred = Deferred<string>()

deferred.promise.then(value => {
  console.log(value)
})

deferred.resolve('done')
```

`Deferred<T>()` returns an object with:

- `promise`: the promise to await.
- `resolve(value)`: settles the promise with a value.
- `reject(error)`: rejects the promise.
- `hasSettled`: `true` after the promise settles.
- `value`: the resolved value, when resolved.
- `error`: the rejection error, when rejected.
- `when(fn)`: runs `fn` once when the promise settles.

## Disposable Work

Use `defer` with explicit resource management to resolve a promise when the
disposable scope exits.

```ts
import { defer } from '@stagas/deferred'

{
  using result = defer(() => 'done')

  result.promise.then(value => {
    console.log(value)
  })
}
```

## License

MIT
