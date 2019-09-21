Hooks let us organize the logic inside a component into reusable isolated units, solving problems such as:
* Huge components that are hard to refactor and test
* Duplicated logic between different components and lifecycle methods
* Complex patterns like render props and higher-order components

### Ground rules:
Although they are functions **YOU MUST NEVER**:
* call Hooks inside loops, conditions, or nested functions--top level ONLY!
* call Hooks from regular JavaScript functions. Only call Hooks from React function components!

### bookmarks
[hooks api](https://reactjs.org/docs/hooks-overview.html)

[effects hook](https://reactjs.org/docs/hooks-effect.html)

[global state management with hooks](https://blog.usejournal.com/global-state-management-with-react-hooks-5e453468c5bf)

[video on hooks](https://medium.com/@dan_abramov/making-sense-of-react-hooks-fdbde8803889)

[use hooks](https://usehooks.com/)

[hooks list](https://github.com/rehooks/awesome-react-hooks)

[hooks api ref](https://reactjs.org/docs/hooks-reference.html)
