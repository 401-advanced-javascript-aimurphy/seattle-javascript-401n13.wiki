## The Expo CLI
### First install expo
`npm install -g expo-cli`

Then run the following commands to create a new React Native project called <ProjectName>, and pick the `blank` configuration:
```
expo init <ProjectName>
cd <ProjectName>
npm start 
```
_In theory, you can also use: `expo start` but some for folks this wasn't working_ 🤔❓

development server should be ready now.

### Next... install expo app to your phone from the app store.

Now your environments are up and you've run the app on your phone, you can modify it and make things!

Open App.js in your text editor of choice and edit some lines. The application should reload automatically once you save your changes.


## ⚠️Caveats
Because you don't build any native code when using Expo to create a project, it's not possible to include custom native modules beyond the React Native APIs and components that are available in the Expo client app.

If you know that you'll eventually need to include your own native code, Expo is still a good way to get started. In that case you'll need to "eject" eventually to create your own native builds. If you do eject, the "React Native CLI Quickstart" instructions will be required to continue working on your project.

If you're integrating React Native into an existing project, you'll want to skip Expo CLI and go directly to setting up the native build environment. Follow "React Native CLI Quickstart" below for instructions on configuring a native build environment for React Native.

## The React Native CLI
### First, housekeeping--install dependencies with homebrew
Node, Watchman, JDK
We recommend installing Node, Watchman, and JDK using Homebrew. Run the following commands in a Terminal after installing Homebrew:
```
brew install yarn
brew install node
brew install watchman
brew tap AdoptOpenJDK/openjdk
brew cask install adoptopenjdk8
```
Node 8.3 or newer.
### 
Watchman is a tool by Facebook for watching changes in the filesystem. It is highly recommended you install it for better performance.

If you have already installed JDK on your system, make sure it is JDK 8 or newer.

### Then install react
`npm install -g react-native-cli`

You'll also need tools like xcode. More info on that [here](https://facebook.github.io/react-native/docs/getting-started)

### Start building...
creating an app is simple as:

`react-native init <ProjectName>`

