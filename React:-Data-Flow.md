# Data Flow

> Data flows down in React, it does not flow up.
- Think of a champagne flute pyramid
- [Medium link on Data-flow](https://medium.embengineering.com/in-react-js-data-flows-in-one-direction-from-parent-to-child-841103ed3aed)
![Diagram](https://miro.medium.com/max/1182/0*35JeHn5u_Kldva32.png)
- Props are passed from parent to child, they can also be combined with state.
> Passomg state into props
```
<MyComponent age={this.state.age}
```
> passing props into state (needed if state is coming from the parent)
```
this.state = {
  age: this.props.age
}
```

# Lifting state up.
- You may find yourself needing the same piece of data in two different places of your component tree.
- This is a very common problem, and one solution is lifting the state up to the nearest common parent.
- Store the state of 'logged in' on the app component and pass it down via props. 
- This means when a rerender occurs due to setting a state of e.g "logged in: true" at the top level, all the child components will re-render too. With the correct data.
- If your child component changes based on props passed down from a parent, then either:
  - option 1: Output in your JSX directly from your props.
```
{ this.props.thing }
```
 - option 2: Use componentDidUpdate() - lifecycle method (more suitable if you are storing props in state, and you want to be able to change just that component in future)
```
class ChildWithLifecycle extends React.Component {
    constructor(props) {
        super(props)
        this.state = {
            loggedIn: this.props.loggedIn
        }
    }
    // Lifecycle method that triggers when parent re-renders and passes new props to child
    componentDidUpdate(prevProps) {
        if (this.props.loggedIn !== prevProps.loggedIn) {
            this.setState({
                loggedIn: this.props.loggedIn
            })
        }
    }

    doThing = () => {
        this.props.clicker()
    }

    render() {
        return (
            <div>
                <h1> { this.state.loggedIn ? 'Logged In' : ' Logged Out' }</h1>
                <button onClick={ this.doThing }> Log me out!</button>
            </div>
        )
    }
}
class ChildWithoutLifecycle extends React.Component {
    constructor(props) {
        super(props)
        this.state = {
            loggedIn: this.props.loggedIn
        }
    }

    componentDidUpdate(prevProps) {
        if (this.props.loggedIn !== prevProps.loggedIn) {
            this.setState({
                loggedIn: this.props.loggedIn
            })
        }
    }

    render() {
        return (
            <div>
                <h1>{this.state.loggedIn ? 'Logged In' : 'Logged Out'}</h1>
            </div>
        )
    }
}
class LoginDecider extends React.Component {
    constructor(props) {
        super(props)
        this.state = {
            loggedIn: true
        }
    }
    handleClick = () => {
        console.log('Logging out')
        this.setState({
            loggedIn: false
        })
    }
    render() {
        return (
            <div>
                <ChildWithLifecycle loggedIn={ this.state.loggedIn} clicker={ this.handleClick }></ChildWithLifecycle>
                <ChildWithoutLifecycle loggedIn={this.state.loggedIn}></ChildWithoutLifecycle>
            </div>
        )
    }
}
```
- React components assume that nothing has changed unless we specifically tell them.

With option 2, the lifecycle method means that you can make further changes to the component, even after the Data has been passed down to it.

