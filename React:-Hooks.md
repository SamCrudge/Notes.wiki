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

```
function App(props) {
    const [count, setCount] = useState(0)
    const [name, setName] = useState(props.name)
    return (
        <div>
            <h1>Hello {name}</h1>
            <p>You clicked {count} times</p>
            <button onClick={() => setCount(count + 1)}>
                Click me
            </button>
        </div>
    )
}
ReactDOM.render(
    <App name="Sarah" />,
    document.getElementById('root')
);
```

You could use setName on a onChange event that would set the name of the input.


# Effect Hook
-Iclude it in our import
```
import React, {useState, useEffect} from 'react'
```
> Anything that would usually be inside a lifecycle method is treated as a side effect
> Replaces the 3 functions componentDidMount/componentDidUpate/componentWillUnmount into a single functions
 - stopping duplicate code

> React runs useEffec() after every render (including the first)
```
  useEffect(() => {
        document.title = `You Clicked ${count} times`
    })
```
changes the title on click to the amount of clicked times.

# Custom hooks
> Basically just normal JS functions with normal JS returns rather than JSX
 - eg: you might need bitcoin prices in lots of places in your application, so make a function to call wherever you need it.
- Custom hook should all start with the word **use** to identify them as a custom hook.
### Custom Hook Component
```
import React, {useState, useEffect} from 'react';
function useBitcoinPrice() {
    const [bitcoinPrice, setBitcoinPrice] = useState(0)
    useEffect(() => {
        fetch('https://api.coindesk.com/v1/bpi/currentprice/gbp.json')
            .then((data)=>{return data.json()})
            .then((data)=> {
                let rate_float = parseFloat(data.bpi.GBP.rate_float).toFixed(2)
                setBitcoinPrice(rate_float)
            })
    })
    return bitcoinPrice
}
export default useBitcoinPrice;
```
> two components calling the same custom hook each have their own state
 - eg: a custom hook to randomly generate a number twice in a component would give you 2 different numbers.

- Only call hooks at the top level of your component (first item of the component)
- not inside loops, conditions or nested functions
