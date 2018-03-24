* [`/src`](https://github.com/Karmello/puzzle-games/tree/master/src) - all source code
* [`/src/js`](https://github.com/Karmello/puzzle-games/tree/master/src/js) - every building block of the application ui
* [`/src/js/api`](https://github.com/Karmello/puzzle-games/tree/master/src/js/api) - everything related to api requests
* [`/src/js/app`](https://github.com/Karmello/puzzle-games/tree/master/src/js/app) - all singletons including `App` component, they're connected to Redux store and dispatch actions
* [`/src/js/pages`](https://github.com/Karmello/puzzle-games/tree/master/src/js/pages) - components that get mounted on specific route enter, all Redux aware
* [`/src/js/game`](https://github.com/Karmello/puzzle-games/tree/master/src/js/game) - everything that can be shared across multiple engines
* [`/src/js/gameOptions`](https://github.com/Karmello/puzzle-games/tree/master/src/js/gameOptions) - ...
* [`/src/js/engines`](https://github.com/Karmello/puzzle-games/tree/master/src/js/engines) - separate games logic, they all inherit from `Game` component and are also Redux aware