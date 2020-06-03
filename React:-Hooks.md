# Hooks

They allow you to use state without having to write a full class.
 ## benefits:
 - less boilerplate
 - No barrier to entry to using state, don't have to understand classes
 

- Hooks are functions that let you 'hook in' to React state and lifecycle features and function components.
- You can use built-in hooks, or you can use your own custom hooks.
- No breaking changes - they are backwards compatible, they can be used side by side with normal classes and functional components.

- An attempt to make React code consist of lots of smaller re-usable functions rather than large cumbersome classes peppered with lifecycle methods.

- Hooks came out in the v16.8.0 so aslong as we're on a more recent version, we can use Hooks.

# State hook
- Include it in our import
```
import React, {useState} from 'react';
```
- useState is considered a 'hook'
 - called inside a function component to add state to it.
 - pass it an array with the states name, name of the function that modifies it.
 - pass the initial value of the state as a param to useState
  - unlike using this.state, it doesn't have to be an object.
- access the variable in the state without having to use this.state
- You can use the state hook as many times as you want in a single component.
```

function App() {

    const [count, setCount] = useState(0)

    return(
        <div>
            <p> You clicked { count } times</p>
            <button onClick={() => setCount( count + 1)}>
                Click me
            </button>
        </div>
    )
}

ReactDOM.render(
    <App />,
    document.getElementById('root')
);
```
Good for Small changes using stateful components.