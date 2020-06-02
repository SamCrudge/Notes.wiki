# Routing

> Allows us to load different components based on URL.
- to do this, we use react-router-dom package
```
npm install react-router-dom
// cancel npm start before you do.

// Index.js
import React from 'react';
import ReactDOM from 'react-dom';
import {Route, Link, BrowserRouter as Router} from "react-router-dom";
import './index.css';
import App from './App';
import * as serviceWorker from './serviceWorker';
import Users from "./Components/Users/Users";
import Contact from "./Components/Contact/Contact";


class Routing extends React.Component {
    render() {
        return (
            <Router>
                <div>
                    <ul>
                        <li>
                            <Link to="/">Home</Link>
                         </li>
                        <li>
                            <Link to="/users">Users</Link>
                         </li>
                        <li>
                            <Link to="/contact">Contact</Link>
                         </li>
                    </ul>
                    <Route exact path="/"  component={ App } />
                    <Route path="/users" component={ Users } />
                    <Route path="/contact" component={ Contact } />
                </div>
            </Router>
        )
    }
}
ReactDOM.render(
    <Routing />,
    document.getElementById('root')
);
```
Using Link like <Users />

# Adding a 404 Page
- Requires importing switch component from react-router-dom
```
import {Route, Link, BrowserRouter as Router, Switch} from 'react-router-dom'
```

Adding Exact with a switch statement for directing to a 404.
```
                   <Switch> // standard switch statement that goes through each URL to check
                      <Route exact path="/" component={App}/>
                      <Route exact path="/users" component={Users}/> //using exact stops /user/dsf
                      <Route exact path="/contact" component={Contact}/>// from working.
                      <Route component={ NotFound }/>//will load this when none of the above match
                   </Switch>
```

