> there are loads of specs and settings for making a React app. there is a lot of setups and it can be quite overwhelming.
>Luckily there is a create-react-app which makes this a lot easier

# Components

Functional Components
 - Functional because they are basically functions.
 - stateless because they do not hold and/or manage state.
 - presentational because they mainly output simple UI elements.

```
const Greeting = () => <h1> Hello I'm a functional component</h1>.
```

 - Class Components
 - class because they are just classes.
 - smart because they can contain logic.
 - stateful because they can hold and/or manage state.
 - Container because they usually hold/contain numerous other components
```
class example extends React.Component {
  render(){
   return (
     <p>hello, I'm a class component</p>
     )
    }
   }
```
