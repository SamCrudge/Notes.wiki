# Event Listeners in React

> all the stuff we told you not to do in the first few weeks, well now you can do it.

```
const Greeting = () => <hr onClick={js code}><h1>hello I'm a functional component</h1>
```

 > there are lots of different built in events listeners, some good ones to know:
 - keyboard
  - onkeyDown()
  - onkeyPress
 -Focus
  - onBlur() - on loss of focus
  - onFocus()
 - Mouse
  - onClick()
  - onDoubleClick()
  - onMouseOver
 - Loads More

# Using your own functions in React
- best practice is to use fat arrow functions so you have the correct scope of **This**.
- Without fat arrows, you need to write extra code to get this to work, otherwise, this will be undefined.
e.g:
```
this.functionName = this.functionName.bind(this) // insert into the constructor to bind the scope of this
```
 Example of having to bind This.
```
class OldBinding extends React.Component {
    constructor(props) {
        super(props);
        this.handleClick = this.handleClick.bind(this)
    }
    // This syntax requires the bind line in the constructor to work
    handleClick() {
        console.log(this)
    }
    render() {
        return (
            <div>
                <button onClick={ this.handleClick }>
                    Click to see 'this
                </button>
            </div>
        )
    }
}
ReactDOM.render(
  <OldBinding />,
  document.getElementById('root')
);
```

# Building a Layout with components
- Create a components directory alongside index.js file.
 - Each Component gets its own directory +file along with any nested components (that do the same thing).
Here are the steps
1. every new file in the project needs:
import React from 'react'

2.Each file then can import its own CSS or assets (images etc)
import './App.css'
import logo from './logo.svg'

3. then go ahead and create the component
```
class Greg extends React.Component {
 render(){
  <h1>Hi Greg!</h1>
 }
}
```

4. you need to report it so it's available elsewhere in your project.
```
exports default Greg
```

5. You then need to import it in another file where you need to use it.
```
import Greg from './Greg'
```

6. Use it!
```
ReactDom.render(<Greg />, document.getElementById('root')
```
[Github repo example](https://github.com/Mayden-Academy/2019-react-bond-fight/tree/master/src)


# Using external Libraries

1. Find something you want on NPM (be sure its a React Module)

2. install via command line into the project
```
npm install react-nyan
```

3. import it
```
import Nyn from 'react-nyan'
```

4. Use it.

<Nyan />

- There are external libraries for loads of things.
