According to the React documentation,

> `useReducer` is usually preferable to `useState` when you have complex state logic that involves multiple sub-values or when the next state depends on the previous one. `useReducer` also lets you optimize performance for components that trigger deep updates because you can pass dispatch down instead of callbacks.

Reducers basically perform some "complex" operation and return a new state value.

GlassX allows you to implement reducers in the context of your global state, however, GlassX reducers are simpler and more efficient to work with. Below is an example reducer:

```ts
const UPDATE_USER: Reducer<State, User> = (state, payload) => {
  console.log("reducer payload", payload);
  return { user: payload };
}
```

This reducer simply logs out a value passed into it and updates the user state with that value. Now to actually work with this function, we'll need to pass this into the `useReducer` method.

```ts
import { useReducer } from 'glassx';

export default function Home() {
  const UPDATE_USER: Reducer<State, User> = (state, payload) => {
    console.log("reducer payload", payload);
    return { user: payload };
  }

  const updateUser = useReducer(UPDATE_USER);
  ...
```

**Note that `useReducer` returns our function back to us. In this case, the function is saved in `updateUser`.**

To change the value of our user state, we'll need to pass the new value into `updateUser` like this:

```ts
import { useReducer } from 'glassx';

export default function Home() {
  const UPDATE_USER: Reducer<State, User> = (state, payload) => {
    console.log("reducer payload", payload);
    return { user: payload };
  }

  const updateUser = useReducer(UPDATE_USER);

  updateUser({
    name: 'Mychi Darko',
    ...
  });
  ...
```

If you're wondering why our `UPDATE_USER` function takes in 2 values, but we pass in only one, that's because the first value will always be passed in by GlassX. That value is the current global state, and so, you can pick up some of your other state values from there like this:

```ts
const UPDATE_VALUE: Reducer<State, 'increment'|'decrement'> = (state, action) => {
  switch (action.type) {
    case 'increment':
      return {count: state.count + 1};
    case 'decrement':
      return {count: state.count - 1};
    default:
      throw new Error();
  }
}

const changeCount = useReducer(UPDATE_VALUE);

changeCount('increment');
```

As you can see, reducers make complex operations a tad easier. You can also write your reducers like this:

## Valueless reducers

This simply means that GlassX reducers can be written to not accept a value, and GlassX won't force you to do so. This means that the example above can look like this:

```ts
const INCREMENT: Reducer<State, null> = (state, payload = null) => {
  return {count: state.count + 1};
}

const increaseCount = useReducer(INCREMENT);

increaseCount();
```

## Async Reducers

Async reducers basically allow you to perform asynchronous operations directly in your reducer.

```ts
import { Reducer } from "react";
import { State } from "glassx/dist/@types/store";

export const ASYNC: Reducer<State, State> = async (state, payload) => {
  const value = await doSomethingAsync(payload);

  return { value };
};
```

## Reusing reducers

One thing to note about `useReducer` is that after passing in your reducer the first time, GlassX saves the reducer in its private store. This means that the next that you want to use a reducer you've already passed into `useReducer`, you only need to call it by name.

```ts
// file1.tsx

const INCREMENT: Reducer<State, null> = (state, payload = null) => {
  return {count: state.count + 1};
}

const increaseCount = useReducer(INCREMENT);

increaseCount();
```

In a different section, or even in that particular file, you can do this:

```ts
// file2.tsx

// We pass in a string which is the name of the reducer
const increaseCount = useReducer('INCREMENT');

increaseCount();
```