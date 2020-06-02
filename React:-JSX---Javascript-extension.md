# JSX
 Syntax extension that allows us to write JS that looks like HTML

```
const NewThing =<img src={user.picture}></img>
```
> as shown above if you want your code to be treated like regular JS you need markers {}.

- You can also next JSX elements just like HTML, however you will need to:
 - use multi-line JSX parenthesis, use () and follow indentation to increase readability eg:
```
const myList = (
 <ul>
  <li>i</li>
  <li>i</li>
  <li>i</li>
  <li>i</li>
 </ul>
)
```
- Use surrounding outer elements - this is a must have, open and closing tags must be the same eg <div> </div>

```
const myList = (
  <li>i</li>
  <li>i</li>
  <li>i</li>
  <li>i</li>
)
```
- Self-closing tags must have closing slashes in JSX eg <img />
- any code in-between <> in a JSX element will be read as JSX, not JS
 - <h1> 5+1</h1>
- if you want it to be treated as regular js, then you need to use markers {}
***
# Markers and scope
 - when you use JS inside your markers, it is inside the same scope as the rest of the JS in the file.
```
const theBestString = 'tralalalala i like react'
ReactDOM.render(<h1>{ theBestString }</h1>, document.getElementById('root'))
```
***
### Using a variable in an img tag.
```
const goose = 'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-goose.jpg'
const gooseImg = <img src={ goose } />
```
***

# Conditionals in JSX
- can't do if statements, as you would expect due to the way, React compiles.
 - Make sure it is in regular JS compatible parts of the code.
 - use ternary statements where if's aren't possible.

```
function coinToss () {
    // randomly return either heads or tails
    return Math.random() < 0.5 ? 'heads' : 'tails'
}
const pics = {
    kitty: 'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-kitty.jpg',
    doggy: 'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-puppy.jpeg'
}
const img = <img src={ pics[coinToss() === 'heads' ? 'kitty' : 'doggy']} />
ReactDOM.render(
  img,
  document.getElementById('root')
);
```
## CSS in React
- class vs className
 - Can't use class in JSX as its reserved word in JS
 - className gets rendered as class
  - so don't use class in your JSX.
