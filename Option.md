# Option

> 🎈 **Fun Fact** - options are mostly inspired by monads used in functional programming, you can read more about them on [Wikipedia](https://en.wikipedia.org/wiki/Monad_(functional_programming))

Options allows you to keep data under generic abstract layer that will make usage of such data more safe. There are no need to check whenever value is empty (`undefined` or `null`) and use your data like you need without additional checking

Options can store deep structures as well but it's not recommended to unwrap this kind of data. Always it's better to dig inside of such object/array and use primitive data types. It will be way way safer and faster as well

> ⚠ **Be careful** - unwrapping cause deep data cloning to keep this data immutable. Data cloning for primitives is cost-free, but rewriting structured data can cause lack of performance

## Usage

Example usage of options looks like:

```typescript
// example data declaration
// can be used ofc any source of data
const person = {
    name: 'john',
    age: 25,
    animals: [
        { name: 'doge', type: 'dog' },
        { name: 'notdoge', type: 'cat' },
    ],
};
const otherPerson = {
    name: 'john',
    age: 25,
    animals: 'juan',
};
const invalidPerson = null;

// somewhere else:
import { maybe, type } from 'byakko/data';

const getCountOfAnimals = (somePerson: any) => maybe(somePerson)
    ._('animals')
    .map(type.array(), x => x.length)
    .getOr(type.int(), 0);

getCountOfAnimals(person); // => 2
getCountOfAnimals(otherPerson); // => 0
getCountOfAnimals(invalidPerson); // => 0
// without errors :)
```

Like you can see above, even if data source is invalid for some reasons, you can to interact conditionally with it. One important thing to remember is that: `null` and `undefined` values aren't recognized as useful data, it's known as `None`

## `maybe()`

Main function allowing to wrap variable into option

```typescript
type maybe<T>(value: T): Option<T>;
```

Example usage:

```typescript
maybe(10); // Option<number> with 10 as value 
maybe('test'); // Option<string> with 'test' as value

// all below are Option<undefined> with undefined as value
maybe(null);
maybe(undefined);
maybe();
```

## `type Option`

Type which allows to describe that Option should be used

```typescript
type Option<T> = typeof Option<T>; // all methods are described below
```

Example usage:

```typescript
import { type, maybe, Option } from 'byakko/data';

const someFunction = (value: Option<string>): Option<number> =>
    value.map(type.string(), x => x.length);

charactersCount(maybe('test')).getOr(type.int(), 0); // => 4
```

## `class Option`

### `Option._()`

Allows you to dig into property of current wrapped value. If such key does not exists you will just get empty option aka none

It's way way better to dig inside of option, instead of getting deep object, because at unwrapping objects are cloned to keep data safe

```typescript
type Option<T>._<K extends keyof T>(key: K): Option<T[K]>;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

const data = {
    deep: {
        deeper: 'hello there!',  
    },
};
const invalidData = 'hello there?';

maybe(data)
    ._('deep')
    ._('deeper')
    .getOr(type.string(), 'alternative'); // => 'hello there'

maybe(invalidData) // or anything else instead of invalidData
    ._('deep')
    ._('deeper')
    .getOr(type.string(), 'alternative'); // => 'alternative'
```

### `Option.getOr()`

Returns value if is not empty (`null` nor `undefined`). If value isn't present then given alternative will be returned. Be careful at unwrapping deep values because this value will be cloned, it's always better to dig using option

It's way way better than `||` operator to get default value, because all falsy values will be recognized as invalid values, simple example of getting wrong value

```typescript
type Option<T>.getOr(
    typeGuard: TypeGuard,
    alternative: T
): T;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

const name = 'name';
const invalidName = null;
const numberName = 10;

maybe(data).getOr(type.string(), 'alt name'); // => 'name'
maybe(invalidName).getOr(type.string(), 'alt name'); // => 'alt name'
maybe(numberName).getOr(type.string(), 'alt name'); // => 'alt name'

// differences between .get() and .getOr()
import { maybe, type } from 'byakko/data';

const unknownValue = 0;
const defaultValue = 10;

const res1 = maybe(unknownValue).get(type.int()) || defaultValue;
const res2 = maybe(unknownValue).getOr(type.int(), defaultValue);

res1; // => 10
res2; // => 0 because it's valid integer
```

### `Option.get()`

It's not recommended method to use at all, but this method allows you unwrap value with cloning it, but without any guarantee that this value exists and is of the correct type

```typescript
type Option<T>.get(typeGuard: TypeGuard): T | undefined;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

const name = 'name';
const invalidName = null;
const numberName = 10;

maybe(data).get(type.string()); // => 'name'
maybe(invalidName).get(type.string()); // => undefined
maybe(numberName).get(type.string()); // => undefined
```

### `Option.map()`

Map value into other. Callback will be not called if value isn't present. Returns option object of result of callback

```typescript
type Option<T>.map<R>(
    typeGuard: TypeGuard,
    fn: (value: T) => R
): Option<R>;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

const data1 = 'test';
const data2 = [1, 2, 3];

maybe(data1)
    .map(type.string(), x => x.length)
    .getOr(type.int(), 0); // => 4
maybe(data2)
    .map(type.string(), x => x.length) // is not even called
    .getOr(type.int(), 0); // => 0
```

### `Option.mapWith()`

Map alternative that allows you to join two options into one, callback will be called only if both of types are correct

```typescript
type Option<T>.mapWith<R, T2>(
    typeGuard1: TypeGuard,
    Option<T2>,    
    typeGuard2: TypeGuard,
    fn: (value1: T, value2: T2) => R
): Option<R>;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

const myName = 'test';

const addAge = (name: Option<string>) => (age: Option<number>) => 
    maybe(name)
        .mapWith(
            type.string(),
            maybe(age),
            type.int(),
            (v1, v2) => `${v1} (${v2}yo)`
        )
        .typeOf(type.string());

maybe(myName)
    .map(type.string(), addAge(20))
    .get(type.string()); // => 'test (20yo)'

maybe(myName)
    .map(type.string(), addAge('20'))
    .get(type.string()); // => 'test'

maybe(20)
    .map(type.string(), addAge(20))
    .get(type.string()); // => undefined
```

### `Option.typeOf()`

Ensure that current value have correct type, in other case value will be dropped and empty option will be returned

```typescript
type Option<T>.typeOf<R>(typeGuard: TypeGuard<R>): Option<R>;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

maybe(10)
    .typeOf(type.string()) // => Option<string>
    .get(type.int()); // => undefined, because has been dropped
```

### `Option.mapArray()`

Map and also test all values in array 

```typescript
type Option<T[]>.mapArray<R>(
    typeGuard: TypeGuard,
    fn: (value: T) => R
): Option<R>;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

const data = [10, '10', [22, '22'], 'test'];

maybe(data)
    .mapArray(type.string(), x => x.length)
    .getOr(type.array(), []); // => [2, 4]

maybe(10)
    .mapArray(type.string(), x => x.length)
    .getOr(type.array(), []); // => []

// both hame same result:
maybe(data)
    .mapArray(type.string(), x => x)
    .getOr(type.array(), []);
    // => ['10', 'test']
maybe(data)
    .getOr(type.array({ of: type.string() }), []);
    // => ['10', 'test']
```

### `Option.alt()`

Set value if currently option is empty

```typescript
type Option<T>.alt(value: T): Option<T>;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

const printMessage = (msg: Option<string>) => {
    const text = msg.getOr(type.string(), '--empty message--');
    console.log(text);  
};

// somewhere else
const opt = maybe(10);
printMessage(opt.alt('message :)')); // => "message :)"
printMessage(opt); // => "--empty message--"
```

### `Option.isSome()`

Check if current value of options isn't `null` nor `undefined`, don't use it before unwrapping, it's useless in such case. If you want to get value just get it using `.getOr()` method. In real life it's just way to avoid no-needed calls

```typescript
type Option<T>.isSome(typeGuard?: TypeGuard): boolean;
```

Example usage:

```typescript
import { maybe, type } from 'byakko/data';

const user = {
    id: maybe<number | string>(undefined),
};

const fetchUser = (u: typeof user, kind: 'id' | 'other') => {
    // fetch user using arguments
};

if (user.id.isSome(type.int())) { // also throw value if it isn't int
    // fetch user data
    // otherwise there are no need to fetch user
    fetchUser(user, 'id');
} else if (user.id.isSome()) {
    // user.id isn't undefined, null nor int
    // user.id can still be something harmful
    fetchUser(user, 'other');
}

// otherwise don't fetch user
// or, you can unwrap value before checking:
// (worse version)

const idInt = user.id.get(type.int());
const idNonInt = user.id.get(type.int());

if (idInt !== undefined) {
    // id is int
} else if (idNonInt !== undefined) {
    // id isn't null, undefined nor int
}
```

### `Option.isNone()`

Check if option have value of `null` or `undefined`

```typescript
type Option<T>.isNone(): boolean;
```

## `joinAllOptions()`

Join multiple options into single, all of them must be present

```typescript
type joinAllOptions<T1, R>(
    options: Option<T>,
    typeGuard: TypeGuard,
    fn: (values: T1[]) => R
): Option<R>;
```

Example usage:

```typescript
import { joinAllOptions, maybe, type } from 'byakko/data';

const x1 = maybe(10);
const x2 = maybe('test');
const x3 = maybe(-1);

const sum = (values: number[]) => values.reduce((a, b) => a + b, 0);

joinAllOptions([x1, x2, x3], type.int(), sum)
    .getOr(type.int(), 0); // => 0, becasue x2 has been dropped

joinAllOptions([x1, x3], type.int(), sum)
    .getOr(type.int(), 0); // => 9
```

## `joinSomeOptions()`

Join multiple options, there will be used only non empty values, given callback will be called always

```typescript
type joinSomeOptions<T1, R>(
    options: Option<T>,
    typeGuard: TypeGuard,
    fn: (values: T1[]) => R
): Option<R>;
```

Example usage:

```typescript
import { joinSomeOptions, maybe, type } from 'byakko/data';

const x1 = maybe(10);
const x2 = maybe('test');
const x3 = maybe(-1);

const sum = (values: number[]) => values.reduce((a, b) => a + b, 0);

joinSomeOptions([x1, x2, x3], type.int(), sum)
    .getOr(type.int(), 0); // => 9

joinSomeOptions([x1, x3], type.int(), sum)
    .getOr(type.int(), 0); // => also 9

joinSomeOptions([], type.int(), x => x.length)
    .getOr(type.int(), -1); // => 0
```
