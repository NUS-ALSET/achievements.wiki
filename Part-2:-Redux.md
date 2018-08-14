**Q: What is Redux and why do we need it?**

1. According to the Redux's [github page](https://github.com/reduxjs/redux), Redux is a "Predictable **state container** for JavaScript apps". State is the data stored in React components, and separation of data and code will make maintaining a big app easier.

2. Redux is essentially a data management tool. React's design is to break down an app to many smaller components, but when these components need to interact with each other like passing data, the data flow can get quite messy. With Redux, all the data to be monitored are stored in a **Store**, and data management becomes more straight-forward. See this picture below from [link](https://medium.com/@mohandere/integrating-create-react-app-redux-react-router-redux-observable-bootstrap-altogether-216db97e89a3):

![reduxState](https://github.com/NUS-ALSET/achievements/blob/master/wiki_images/DevGuide/wiki_redux_reduxstateimg.jpeg)

3. The workflow of Redux is summarized in this picture from [link](https://medium.freecodecamp.org/how-to-model-the-behavior-of-redux-apps-using-statecharts-5e342aad8f66), note the end-result is **`UI = render(data)`**, and the *data/states* are managed by Redux's store:

![reduxWorkFlow](https://github.com/NUS-ALSET/achievements/blob/master/wiki_images/DevGuide/wiki_redux_reduxworkflow.jpeg)

 
**Q: What are the three design principles of Redux?**

[From Dan's Egghead tutorials](https://egghead.io/lessons/react-redux-the-single-immutable-state-tree) on Redux:

1. First principle of Redux: **the single immutable state tree**. For the React app with Redux, you are going to represent the whole state of your application as a **single JavaScript object**. All mutations, and changes the state in Redux are explicit. It is possible to keep track of all of them.

2. The second principle of Redux is: **the state tree is read-only/immutable**. Instead, anytime you want to change the state, you need to **dispatch an action**. 

An action is a plain JavaScript object describing the change. Just like **the state is the minimal representation of the data in your app**, the **action is the minimal representation of the change to that data**.

The structure of the `action` object is up to you, but it must have a `type` property, which cannot be `undefined`. Different apps will have different `types` of `actions`. 

Components do not need to know how the states are being changed, it just need to **dispatch an action**. 

Now you know the second principle of Redux -- the state is read only. The only way to change the state tree is by dispatching an action. An action is a plain JavaScript object, describing in the minimal way what changed in the application. Whether it is initiated by a network request or by user interaction, any data that gets into the Redux application gets there by actions.

3. The third and last principle of Redux is: All Redux applications have to implement **the reducer: a function that calculates the next state tree based on the previous state tree and the action being dispatched, to DESCRIBE STATE MUTATION**

The **state mutations in your app need to be described as a pure function** that takes the previous state and the action being dispatched and returns the next state of your application.

Inside any Redux application, there is one particular function that takes the state of the whole application and the action being dispatched and returns the next state of the whole application. **It is important that it does not modify the state given to it. It has to be pure, so it has to return a new object.**

![reduxstoreandaction](https://github.com/NUS-ALSET/achievements/blob/master/wiki_images/DevGuide/wiki_redux_reduxstoreandaction.png)

picture from [link](http://arqex.com/1087/using-redux-devtools-without-redux)

**Q: What are Pure and Impure functions?**

[From Dan's Egghead tutorials](https://egghead.io/lessons/react-redux-the-single-immutable-state-tree)

```javascript
// Pure functions
function Square(x) {
    return x*x;
}
function SquareAll(items) {
    return items.map(Square);
}

// Impure functions
function square(x) {
    updateXinDatabase(x);
    return x*x;
}
function squareAll(items) {
    for (let i=0; i<items.length; i++) {
        items[i] = Square(items[i]);
    }
}
```

* Pure functions are the functions whose returned value depends solely on the values of their arguments.

* Pure functions do not have any observable side effects, such as network or database calls. The pure functions just calculate the new value. You can be confident that if you call the pure function with the same set of arguments, you're going to get the same returned value. They are predictable.

* Pure functions do not modify/mutate/overwrite the values passed to them.

On the opposite, impure functions may call the database or the network, they may have side effects, they may operate on the DOM, and they may override the values that you pass to them. This is going to be an important distinction because some of the functions that you're going to write in Redux have to be pure, and you need to be mindful of that.

**Q: What is a reducer?**

From [Official docs](https://redux.js.org/basics/reducers):

Reducer is named as such in Redux because it is the **reducer** usually passed to `Array.prototype.reduce(reducer, initialValue)` *[this article](https://www.airpair.com/javascript/javascript-array-reduce) and [MDN docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)*:

```javascript
const reduceWithoutReducer = [1,2,3].reduce((accumulatedValue, nextItem) => {
  return accumulatedValue + nextItem;
}, 0); // reduced to a value of 6;

const reducer = (accumulatedValue, nextItem) => (accumulatedValue + nextItem);
const reduceWithReducer = [1,2,3].reduce(reducer, 0);
```
Similarly, in Redux's reducer: **`(state, action) => newAccumulatedState`**.

**Q: When does Redux need middleware? And what is Redux middleware?**

![ReduxMiddleware](https://github.com/NUS-ALSET/achievements/blob/master/wiki_images/DevGuide/wiki_redux_middlewareflow.jpeg) *[img source](https://medium.com/innovatube/redux-th%E1%BA%ADt-l%C3%A0-%C4%91%C6%A1n-gi%E1%BA%A3n-ph%E1%BA%A7n-cu%E1%BB%91i-4155b1cfed03)*

Redux without any other third-party libraries is unable to deal with asynchronous actions, for example. So when we need to fetch ajax data we have to use middleware. According to redux official [docs](https://redux.js.org/advanced/middleware):
> provides a **third-party extension** point between dispatching an action, and the moment it reaches the reducer. **People use Redux middleware for logging, crash reporting, talking to an asynchronous API, routing, and more**.

Please note that middleware is in between **`action`** and **`reducer`**.

Some of the middleware libraries used in this app are:
- **redux-logger** for automatic logging of store/action changes
- **redux-thunk** "allows you to write action creators that return a function instead of an action"
- **redux-saga** for more `async actions`
- **connected-react-router** for routing

**Q: How is the redux-devtools-extension being used in this app?**

The development tool we used is [Redux-devtools-extension](https://github.com/zalmoxisus/redux-devtools-extension). First install the extension for your browser. Then in the app, you can either install a npm package `npm install --save-dev redux-devtools-extension`, or modify the `createStore()` with `window.__REDUX_DEVTOOLS_EXTENSION__` or `window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__`.
