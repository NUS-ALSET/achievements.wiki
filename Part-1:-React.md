**Q: How does React manipulate HTML elements, similar to plain JS?**

_from Kent Dodds' Egghead [tutorial](https://egghead.io/lessons/react-create-html-elements-with-react-s-createelement-api)_

In plain JS, a HTML DOM can be manipulated with `createElement`, `textContent`, `innerHTML`, `insertAdjacentElement`, `appendChild` and etc:
```HTML
<div id="root"></div>
<script>
  var element = document.createElement("div");
  element.textContent = "Hello world";
  element.className = "container";
  document.getElementById("root").appendChild(element);
</script>
```
In **React**, it provides an API/library to manipulate the HTML DOM through its own **React Element** (object representation of the HTML DOM, or virtual DOM):
```HTML
<div id="root"></div>
<script>
  var element = React.createElement(
    "div",
    {className: "container"},
    "Hello world"
  );
  ReactDOM.render(element, document.getElementById("root"));
</script>
```
The most fundamental building block of React is **React Element**. JSX and `React.Component` makes generating React Elements easier.

**Q: What is the structure of the React app?**
```
/src/
├── achievementsApp (global configs of the app)
├── assets (static files)
├── components (presentational components)
├── containers (stateful components)
├── includes (for git submodules in future versions)
└── services (interaction with backend)
```
**Q: What is the difference between components in `/src/components` and in `/src/containers`?**

It’s splitting code by connected and presentational components. Items at `/src/components` has no clue about redux store when `/src/containers` assumes all responsibility for working with this stuff. Our components not fully idiomatic since they still aware of `actions` and `dispatch`, eventually they should be refactored to use specific props actions passed from parent containers. You could find more info at (https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0).

**Q: Why some components are `React.PureComponent` while others are `React.Component`?**

`React.PureComponent` is related to a special (grouped under rarely used section in [official doc](https://reactjs.org/docs/react-component.html#shouldcomponentupdate)) lifecycle method in React called `shouldComponentUpdate`:
```
shouldComponentUpdate(nextProps, nextState)
```
> Use `shouldComponentUpdate()` to let React know if a component’s output is not affected by the current change in state or props. **The default behavior is to re-render on every state change, and in the vast majority of cases you should rely on the default behavior.**

> `shouldComponentUpdate()` is invoked before rendering when new props or state are being received. Defaults to true. This method is not called for the initial render or when forceUpdate() is used.

> **This method only exists as a performance optimization.** Do not rely on it to “prevent” a rendering, as this can lead to bugs. **Consider using the built-in PureComponent instead of writing shouldComponentUpdate() by hand.** PureComponent performs a shallow comparison of props and state, and reduces the chance that you’ll skip a necessary update.

From [official definition](https://reactjs.org/docs/react-api.html#reactpurecomponent) `React.PureComponent` is similar to `React.Component`:
> The difference between them is that `React.Component` doesn’t implement `shouldComponentUpdate()`, but `React.PureComponent` implements it with a shallow prop and state comparison.

> **If your React component’s `render()` function renders the same result given the same props and state**, you can use `React.PureComponent` **for a performance boost in some cases.**

**Q: How do you style the text with `<Typography />`, instead of having separate CSS files?**

The UI library we use is [Material-UI](https://material-ui.com/). `<Typography />` is one of Material-UI's components that make it easier to develop with consistent styles. 

**Q: `APP_SETTING` from `/src/achievementsApp/config.js` is in charge of  `<AppBar />`’s color, either “inherit” or “primary”. In the source file, it is defined as:   `isSuggesting: window.location.href.includes("isSuggesting=true")`. What does the `isSuggesting` do? And “inherit” is defined as white right?**

`window.location.href.includes("isSuggesting=true")` is to detect the URL query parameter `isSuggesting`. `isSuggesting` is just URL flag that enables some visualization features like alternative colors and buttons. In fact, it’s just a temporary thing, eventually all changes under this flag should be merged in basic version or removed.

To specify `isSuggesting` flag manually in URL, add the URL parameter before the hash router's `#`, like `https://achievements-dev.firebaseapp.com/?isSuggesting=true#/home`

**Q: What is the difference between Cohort and Cohorts in src/containers**

`Cohorts` provides list of cohort and `Cohort` provides list of Courses belong to single Cohort

**Q: What is the hash key doing in the URL?**

Before commit [e6a06b](https://github.com/NUS-ALSET/achievements/commit/e6a06b732425b5009b9ee8927c97cbd56f561f7a#diff-b9cfc7f2cdf78a7f4b91a753d10865a2), we used the `HashRouter` from `react-router-dom` to differentiate the URL routing. 

After that commit, we switched to `connected-react-router` library:
```javascript
// /src/containers/AppFrame/AppFrame.js
import { Route } from "react-router-dom";
import { ConnectedRouter as Router } from "connected-react-router";
```

/src/App.js pass the `history` props to /src/containers/AppFrame/AppFrame.js:
```javascript
// /src/App.js
import { createHashHistory } from "history"; // Hash History used in this app
const history = createHashHistory();
const store = configureStore(undefined, history);
<AppFrame history={history}/>

// /src/containers/AppFrame/AppFrame.js
<Router history={history}>
```

The `history` library works alongside `react-router-dom` library, and both are from ReactTraining ([github](https://github.com/ReactTraining/history)).

Hash history usually will work _without any server configuration_. The URL will look something like: http://www.example.com/#/route1/route2/

For more discussion see this StackOverflow page [link](https://stackoverflow.com/questions/35015155/react-router-why-the-preference-for-browserhistory-over-hashhistory/42157741#42157741) :1st_place_medal: 

**Q: Some of the Components in this app are returning `<Fragment>{child elements}</Fragment>`. What is the `<Fragment />` here?**

`<Fragment>` is from React official library. We can use `<Fragment>` or `<React.Fragment>` to wrap multiple elements, since “Adjacent JSX elements must be wrapped in an enclosing tag”, instead of keep using `<div></div>`. 



## How to set-up and get the app working on your local system(for developers):
1. Clone the achievements repo. 
`git clone https://github.com/NUS-ALSET/achievements.git`
2. cd to 'achievements'.
3. Make sure you have yarn installed on your system. (For Mac: `brew install yarn`)
4. cd achievements/function. Run 
`yarn`
5. cd achievements/. Run: `yarn` and then `yarn start`.
Runs the app in the development mode.
Open http://localhost:3000 to view it in the browser.
