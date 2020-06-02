# Life Cycle

- Exactly what it sounds like, the timeline from creation to the destruction of a component.
- There are lifecycle methods built-in, that are automatically triggered along the timeline that you can hook into.

> Activated at the correct time by React

- Component rendered to the DOm for the 1st time is called 'mounting' - Lifecycle method to hook into that is componentDidMount().
- The component is removed from the DOM is called 'unmounting' - lifecycle method to hook into that is componentWillUnmount().
```
class Clock extends React.Component {
    constructor(props) {
        super(props);
        this.state = {
            date: new Date()
        }
    }

    componentDidMount() {
        this.timerID = setInterval(
            () => this.tick(),
            1000
        )
    }

    tick() {
        this.setState({
            date: new Date()
        })
    }

    render() {
        return (
            <div>
                <h1>Hello world</h1>
                <h2>it is {this.state.date.toLocaleTimeString()}</h2>

            </div>
        )
    }
}
```

The clock example Hooks into the componentDidMount lifecycle method to kickoff a setInterval that updates state every second.
- setState() is the method that updates state and triggers a re-render - don't just manually overload the state! it won't do anything
```
class ButtonExample extends React.Component {
    constructor(props) {
        super(props);
        this.state = {
            isToggleOn: true
        }
    }

    handleClick = () =>
        this.setState({
            isToggleOn: (!this.state.isToggleOn)
        })

    render() {
        return (
            <div>
                <button onClick={this.handleClick}>
                    { this.state.isToggleOn ? 'ON' : 'OFF'}
                </button>
            </div>
        );
    }
}

ReactDOM.render(
        <ButtonExample/>,
    document.getElementById('root')
);
```
