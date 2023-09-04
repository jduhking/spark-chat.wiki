
Welcome to the spark-chat knowledge base

# Redux Toolkit

Spark Chat uses redux toolkit to manage state

### Documentation
- [Redux Toolkit Docs](https://redux-toolkit.js.org/)

- This is a great video on how to write modern redux
[Let’s Learn Modern Redux! (with Mark Erikson) — Learn With Jason](https://www.youtube.com/watch?v=9zySeP5vH9c&t=3133s)

## What is Redux?
An external place to store state where any component in your application can access it without having to pass data from component to component.
You can think of Redux as something that lives external to any React component that you can store variables inside of.

## Simple Counter example

1. First thing we should do is to add Redux Toolkit and React-Redux to your project

```
npm install @reduxjs/toolkit@next react-redux
```

2. Inside your src folder create a folder called 'features'
What is recommended for modern redux is a feature folder idea. You pick some concept in your application, and we put all the code related to that feature in one file/folder

We want to put as much logic as you can for a given feature in a file called a _slice_ file. It represents the logic and the data for one slice of your redux state. This is known as the DUCKS pattern.

so the feature folder structure should look like this.

```
└── src/
    └── features/
        └── counter /
            └── counter-slice.ts
```

3. Next, in our counter-slice.ts, we want to import a function createSlice and type PayloadAction from redux toolkit

```ts
import {createSlice, PayloadAction } from '@reduxjs/toolkit'
```

- If you're creating a Redux app, createSlice is the main api function you're going to use to define your Redux logic.
- PayloadAction is a typescript type that represents "this is the contents of one given action object"

So we're making a counter, so we really only need a number to represent state. 

Let's define an interface called CounterState

```ts
interface CounterState {
    value: number;
}
```
We need to define the initial state of the counter
```ts
const initialState: CounterState = {
    value: 0
};
```
We need to define the slice, that contains the reducer logic
```ts
const counterSlice = createSlice({
    name: 'counter',
    initialState, 
    reducers: {
        incremented(state) {
            state.value++
        } 
    }
})
```
Finally, at the bottom of the file we need to export the reducer functions
```ts
export const { incremented } = counterSlice.actions
export default counterSlice.reducer
```

And Voilà! That is the basic shape of what we call a redux slice.

1. Use the createSlice API, define what your state is
2. Define one or more reducer functions to apply updates to your state
3. Export action creators, export the reducer that handles all those cases

This is the entire code:

```ts
import {createSlice, PayloadAction } from '@reduxjs/toolkit'

interface CounterState {
    value: number;
}

const initialState: CounterState = {
    value: 0
};

const counterSlice = createSlice({
    name: 'counter',
    initialState, 
    reducers: {
        incremented(state) {
            state.value++
        } 
    }
})

export const { incremented } = counterSlice.actions
export default counterSlice.reducer
```

Now we need to set up our Redux store, which is a one time thing for our application

1. Create a folder in src called app
2. Inside app, create a file called store.ts

src directory should look like this:

```
└── src/
    ├── app/
    │   └── store.ts
    └── features/
        └── counter /
            └── counter-slice.ts
```

Inside store.ts we're going to import a function called configureStore from redux toolkit as well as our reducers

```ts
import { configureStore } from '@reduxjs/toolkit'
import counterReducer from '.../features/counter/counter-slice'
```

Next we're going to add the following code:

```ts
export const store = configureStore({
   reducer: {
      counter: counterReducer,
   },
})
```

Next we want to export some types that are based on our store itself

```ts
export type AppDispatch = typeof store.dispatch 
export type RootState = ReturnType<typeof store.getState>
```
> We're taking the store's dispatch function, asking typescript its type and exporting it
> We're basically using typescripts' inference to figure out as much as possible for better code readability

The whole code for store.ts should look like this:

```ts
import { configureStore } from '@reduxjs/toolkit'
import counterReducer from '../features/counter/counter-slice'

export const store = configureStore({
   reducer: {
     counter: counterReducer,
   },
})

export type AppDispatch = typeof store.dispatch
export type RootState = ReturnType<typeof store.getState>
```
