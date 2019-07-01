# Chapter 2 - Adding webpack to the mix

Adding webpack is trivial, I just used `yarn add -D` to add bunch of things

```bash
yarn add -D webpack webpack-cli webpack-node-externals
```

The config file is the simplest posibile, with some spices thrown in to generate a file that would run in node (as opposed to a browser):

```javascript
const path = require('path');
const nodeExternals = require('webpack-node-externals');
const config = {
    entry: './src/index.js',
    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'server.js'
    },
    mode: 'development',
    target: 'node',
    externals: [nodeExternals()]
};

module.exports = config;
```

Let's also update our scripts in `package.json` so that we can do a `yarn start`, like civilized people do:

```json
"scripts": {
    "start": "webpack && node dist/server.js"
  }
```

Ok, time to run it 🤞using `yarn start` aaaaand...

```bash
🚀 Server ready at http://localhost:4000/
```

Wowza!
