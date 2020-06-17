*This page explains the packages in our React Front End*

### This is `frontend/package.json` as of writing, with comments
```javascript
"dependencies": {
    "@material-ui/core": "^4.10.1",
    "@material-ui/icons": "^4.9.1",
    "@testing-library/jest-dom": "^4.2.4",      // Part of Create React App (1)
    "@testing-library/react": "^9.3.2",         // Part of Create React App
    "@testing-library/user-event": "^7.1.2",    // Part of Create React App
    "@types/react-redux": "^7.1.9",             // These are Typescript types (2)
    "@types/react-router-dom": "^5.1.5",        // These are Typescript types
    "antd": "^4.3.1",
    "immer": "^6.0.9",                          // This is a library to make it easier to write reducers (3)
    "react": "^16.13.1",
    "react-dom": "^16.13.1",
    "react-redux": "^7.2.0",
    "react-router-dom": "^5.2.0",               // React Router (5)
    "react-scripts": "3.4.1",                   // Part of Create React App
    "redux": "^4.0.5",
    "redux-observable": "^1.2.0",               // Redux middleware (4)
    "rxjs": "^6.5.5",                           // ReactiveX (4)
    "typescript": "^3.9.5"                      // Typescript (2)
  },
```

### Create React App *

While it may sound like Create React App (CRA) is just a way to start a React project, it actually does a *lot* more. The details are not important to know, other than: 

- There is a lot of configuration that is hidden and unchangeable.

  - Example: `yarn start` runs a slow version of the app. It's slow because it has extra things running that help us debug. To publish the front end, we need to do `yarn build`, and this always creates the fast version inside the `build` folder.

  - To modify any behavior we need, we need to do what's called *ejecting* the app. This makes the configuration customizable. The app needs to be published eventually. We will learn about deployment later in a workshop. To make things easier, we may need to *eject*. (We do not lose any features when we eject.)


#### Summary: CRA does a lot of things for us other than React and ReactDOM do alone. Ejecting CRA lets us have full control over it, which may be helpful for deployment.

### TypeScript (TS) and @types *
TS is very good for both React (front end) and NodeJS (back end) development, *much* more useful than in the CS310 project, where most of the code was for validating queries of random shape. However, if it feels overwhelming, you do not have to add type annotations, in other words, you can just write JavaScript code and you will only be given errors when the code you write would have otherwise caused the App to crash.

The main benefit of TS is code suggestions. When you have a defined type, what you have is a contract, and the code editor can help you abide the contract. As an example, here is the `Footer` React Component from our app (`frontend/src/containers/footer/Footer.tsx`). The editor immediately tells you the only 4 strings that `Fab`'s color can be. (`Fab` is a component from Material UI). This is possible because Material UI comes with TS types.

![image](https://user-images.githubusercontent.com/61474884/84865029-6c491580-b02c-11ea-9d88-76b08e074b44.png)

Another example is import autosuggestions:

![image](https://user-images.githubusercontent.com/61474884/84865626-66076900-b02d-11ea-8fb0-4a7703c4c0d3.png)

#### `@types/<package-name>`
You may have noticed that some packages start with `@`, such as `@material-ui/core` and `@types/react-redux`. The `@` sign refers to the organization (e.g. a company) that the package belongs to. `@types` is an organization that provides TypeScript types for JavaScript libraries that do not come with types (the things that allow TS to give code suggestions).


