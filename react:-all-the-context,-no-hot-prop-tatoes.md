# context 
_passing data down the tree without manually passing props at each level_

You can pass to ANY descendant, not just direct parent to child and through and through

### make a new context
`const MyContext = React.createContext(defaultValue);`

### create a provider 
...that can wrap around the app--any child inside the provider can access the data, no more passing down the props.
`<MyContext.Provider value={/* some value */}>`
you access the data in the child by creating a consumer. 

### the consumer tag 
```
<MyContext.Consumer>
  {value => /* render something based on the context value */}
</MyContext.Consumer>
```
the consumer tag refers to the provider, and whatever is inside of the consumer tag recieves the data from the provider. --@10:45 or so from [wesbos](https://youtu.be/XLJN4JfniH4?t=645)

### putting it all together?
```
// Theme context, default to light theme
const ThemeContext = React.createContext('light');

// Signed-in user context
const UserContext = React.createContext({
  name: 'Guest',
});

class App extends React.Component {
  render() {
    const {signedInUser, theme} = this.props;

    // App component that provides initial context values
    return (
      <ThemeContext.Provider value={theme}>
        <UserContext.Provider value={signedInUser}>
          <Layout />
        </UserContext.Provider>
      </ThemeContext.Provider>
    );
  }
}

function Layout() {
  return (
    <div>
      <Sidebar />
      <Content />
    </div>
  );
}

// A component may consume multiple contexts
function Content() {
  return (
    <ThemeContext.Consumer>
      {theme => (
        <UserContext.Consumer>
          {user => (
            <ProfilePage user={user} theme={theme} />
          )}
        </UserContext.Consumer>
      )}
    </ThemeContext.Consumer>
  );
}
```
### ⚠️ need to check out these links and post the best ones:

[all the context links](https://github.com/diegohaz/awesome-react-context)

[this one](https://www.youtube.com/watch?v=9Ilq6G-VMyQ) is basically my husband's doppleganger. 