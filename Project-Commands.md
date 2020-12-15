# Project Commands

## `npm:prestart`

It calls [`npm:build:main`](#npmbuildmain) and [`npm:build:preload`](#npmbuildpreload) concurrently to generate valid JavaScript code from the TypeScript sources.
This is done via [webpack](https://webpack.js.org/).

## `npm:start`

Before the app can be started in development mode, it first must compile the TypeScript sourcecode for the electron main process and the preload script into executable JavaScript code.
This is done via the [`npm:prestart`](#npmprestart) script in the `package.json`.

After the compilation in prestart is done, there are two npm scripts started concurrently, the [`npm:start:main`](#npmstartmain) and the [`npm:start:renderer`](#npmstartrenderer).
If one of the processes stops, the other process with be stopped, too.

This two processes start the webpack development server from `react-scripts` and the Electron app.

## `npm:start:main`

## `npm:start:renderer`

## `npm:build`

## `npm:build:main`

Compiles the Electron main process script from TypeScript sourcecode to valid JavaScript code using [webpack](https://webpack.js.org/).

Webpack is configured through the `webpack.main.js`.
The entry file is `electron/main/electron.ts` and it uses the [ts-loader](https://www.npmjs.com/package/ts-loader) to compile it.
All code will be packaged to the `build` folder in the `electron.js` executable script which will be used from the `npm:start:main` script and the packaged application.

## `npm:build:preload`

Compiles the Browser Window preload script from TypeScript sourcecode to JavaScript code using [webpack](https://webpack.js.org/).

Webpack is configured through the `webpack.preload.js`.
The entry file is the `electron/preload/preload.ts` and it uses the [ts-loader](https://www.npmjs.com/package/ts-loader) to compile it.
All code will be packages to the `build` folder in the `preload.js` script which will be preloaded by any opened Electron browser window.

## `npm:build:renderer`

Builds the React app for production to the `build` folder.
It correctly bundles React in production mode and optimizes the build for the best performance.

It calls the build part from `react-scripts` to packages the React app.

## `npm:postinstall`

Installs app dependencies from [electron-builder](https://www.electron.build/).

## `npm:test`

Launches the test runner in the interactive watch mode.
It calls the test part from `react-scripts` to internally start jest in watch mode.

## `npm:style`

## `npm:lint`

## `npm:package`

## `npm:package:linux`

## `npm:package:win`

## `npm:package:mac`
