# React

A front end library for building UIs in JavaScript.
It's very fast.
Separation of concerns in the classic sense is out of the window

now by functionality instead of language.

React supports browsers down to IE9
 - using polyfill (with code that help with backwards compatibility.)

# Top-level components

React is component-based
 - Components are small, reusable pieces of code
 - They are self-contained units of HTML, CSS and JS.
- Components can be nested.

# The Virtual DOM
- is what makes React fast and smooth.
- sometimes called the shallow DOM or the shadow DOM
- it's a shallow (not as detailed) copy of the real DOM.
 - this allows it to be updated much faster because it's not detailed.
 - After the virtual DOM has changed, it's then compared to a snapshot of the real DOM prior to the change.
 - This means that only the changed elements need to re-render.
- way more efficient.


1. The virtual DOM gets updated
2. The virtual DOM gets compared to what it looked like before you updated, React figures out which objects have actually changed.
3. The changed objects, and only the changed objects, get updated on the real dom
4. Changes on the real dom cause the screen to change.

