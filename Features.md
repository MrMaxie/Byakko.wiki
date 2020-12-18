Main features:
1. Logic
  - `App` - main application class
  - services
    - `Router` - routing master
    - `Logger` - extension communication broker
  - mvc
    - `Model` - store class
    - `Controller` - hidden, inner purpose
      - `class@asController` - make controller from class
    - `Action` - hidden, inner purpose
      - `method@asAction` - make action from method
2. Data
  - `ref` - accessor, for class property getter and setter, example: `ref(store, 'name')`
    - `ref<T>(obj, key).get(): T;`
    - `ref<T>(obj, key).set(value: T): void;`
  - `task` - long-running task operator, promised result, progress and current status events
  - `Monad` - monad class
    - `maybe<T>(value: T): Monad<T>;` - returns value inside of monad, even empty one if needed
    - `some<T>(value: T): Monad<T>;` - returns only non-empty monad
    - `none<T>(): Monad<T>;` - returns empty monad as non-empty
    - `Monad<T>.valueOr(alt: T): T;` - returns value or given alternative
    - `Monad<T>.get(key: keyof T): T[keyof T];` - returns monad of property if array/object
    - `Monad<T>._(key: keyof T): T[keyof T];` - alias of `Monad<T>.get(key: keyof T): T[keyof T];`
    - `Monad<T>.do<R>(cb: (value: T) => R): Monad<R>;` - transform monad into another
    - `Monad<T>.clone(): Monad<T>;`
  - `Result` - monad-like class for result, that contains monad as well
    - `success<T>(value: T): Result<T>;` - success result
    - `failure<T>(message?: string): Result<T>;` - failure result that mimic success
    - progress, promise?
3. Components
  - view
    - `<If />` - conditional, truly or custom function
    - `<Unless />` - conditional, falsy or custom function
    - `<Each />` - custom, thru filter and map renderrer
