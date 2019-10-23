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

# Done Building, Ready to Deploy?

_tips from [Spencer Carli](https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed)_

Many React Native developers came to mobile development from a background of web development (like me). That’s one of the reasons React Native is appealing — it’s so much like the web.
But because of this we often have a gap of knowledge, namely around bringing the app to production. The web has its challenges but mobile development has a different set of challenges — challenges we may not necessarily be familiar with.

I know this is something I struggled with so I wanted to put together a quick checklist of tasks you can use to successfully bring your React Native app to production.

**iOS**
* Add basic offline support. A network connection isn’t guaranteed (especially if you’re targeting emerging markets) so test things on a disconnected device or at least one with a slow connection
* Spend time on your release management. I don’t automate much but I do try to make it as easy and error free as possible. Tools like Fastlane and CodePush help a ton.
* Create a development account with apple (this can take some time for verification so do it early — 9/year)
* Add app icons to your app (I typically use this tool to generate all necessary sizes)
* Add splash screens to your app (I typically use this tool to generate all necessary sizes)
* Create a new explicit app id on developer.apple.com (this gives you more flexibility in the future rather than using a wildcard)
* Select your explicit app id as the bundle identifier in Xcode
* Create development and production certificates for your app (Fastlane match can help with this)
* Create development and production provisioning profiles for your app (Fastlane match can help with this)
* Create app in iTunes Connect
* Upload
* BOOM!

## But First--some anatomy
also from [Spencer Carli](https://medium.com/react-native-training/understanding-react-native-deployments-6e54157920b7)
React Native = Native Code (Objective C for iOS) + JavaScript

The native code manages, well, the native stuff. It’s written in Objective-C (iOS) or Java (Android), and you’ll rarely have to work with it and even when you do it will likely be minor work.
Though you as an app developer rarely touch it that doesn’t mean it’s a minor piece of a React Native app — it’s a large piece of the puzzle. What React Native does is take your JavaScript and use that logic to interact with the native code. In short: React Native exposes many native APIs to us.