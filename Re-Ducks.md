#### lots of boiler plate + magic = redux = context + reducer

![](https://media.giphy.com/media/ltar4lk7eBkCA/giphy.gif)

## REDUX SOLVES!...the same problem context did: GLOBAL STATE

(see FRV w/John @ 839pm 1 OCT 19)
redux is context under the hood, it is also reducer (the switch case thing)

Pros on context:
* you are in control because you are in control
* because you you wrote the API

CONs: 
* it's complicated at scale
* multiple APIs

Store, made at a high level, has your global state and all the functions to change the state 
it is super consistent.

redux is important for multiple things that need different kids of state.--growing apps that need to share stuff need redux

[*wiring up a dumb little app*](https://codesandbox.io/s/pedantic-paper-gu7lj)

Redux is on NPM:
`npm install --save redux`

links:
[fcc redux](https://www.freecodecamp.org/news/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6/)

[testing in jest](https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9)

[more jest testing](https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1)

[intro to redux](https://redux.js.org/introduction/getting-started)