# Updating state in Seconds

## Clock Example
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
                <h1>Hello World</h1>
                <h2>It is {this.state.date.toLocaleTimeString()}</h2>
            </div>
        )
    }
}
ReactDOM.render(
  <Clock />,
  document.getElementById('root')
);
```

Setting tick rate of update every '1000" milliseconds currently.
componentDidMount() and componentDidUnmount()