# Props
- A method of data transfer from parent to child.
- Define the data you wish to send in the parent comment as a custom attribute

```
<MyComponent createdBy="Ash" />
```

- data passed can be strings, objects, arrays or functions.
- this accessed inside the child component.

```
<p> this component was made by:{this.propers.createdBy}</p>
```

- Can be handed down the chain as many times as you want with inheritance.
- information flows down the tree.

Props class
```
import React from "react";
import './Button.css'

class Button extends React.Component {
    render() {
        return (
            <a  className="btn" href={this.props.url}>Click Here</a>
        )
    }
}

export default Button
```

App usage.
```
import React from 'react';
import Header from './Components/Header/Header'
import Main from './Components/Main/Main'
import './App.css';
import Sidebar from "./Components/Main/Sidebar/Sidebar";
import Footer from "./Components/Footer/Footer";
import Button from "./Components/Button/Button";

function App() {
  return (
    <div className="App">
      <Header />
      <Button url="https://www.google.com" text="Go to Google" />
      <div className="coupled">
          <Main />
          <Sidebar />
      </div>
        <Button url="https://www.twitter.com" text="Go to Twitter"/>
      <Footer />
    </div>
  );
}

export default App;
```

# Sate

- Data storage location local to the current class you are in.
- Only available in class components
- State is private and fully controlled by the component.
- When state is updated, it triggers a re-render of the component in the DOM and all its children.
- Since we're dealing with classes, we need a constructor to tell it what to do each time it sets up.

1. We pass props into the constructor as a param to get access to them in the class
2. We must then call Super(props) because that is a method that is defined on React.Component ( that you re extending) that gives you access to 'this' in the correct. Don't need to understand exactly why, just that this is the behaviour.

3. The constructor allows you to use this.state to add things into the object that can be referenced elsewhere in the class -in the clock example the date is calculated and stored in the state every time the component is rendered
 - the construct can be used to define the initial state of the component.

- setState() is a method to update the state of a class and trigger a re-render - don't just manually overload the state object, it won't do anything.
- In the clock example, our clock displays a fixed time that represents when it was created - and it never changes.
- that's no good, so to fully understand how to use state we must first talk about lifecycle.

