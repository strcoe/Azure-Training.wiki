## Setting up the Project

### Initialise Node and package installation: 
 mkdir AngularWebpackApp 
 cd AngularWebpackApp
 npm init -y
 npm install html-webpack-plugin copy-webpack-plugin typescript webpack —save-dev
 npm install ejs express-save

### Create our applications entry point:
`touch webpack.config.js`
`touch server.js`
`mkdir -p src/assets/img`
`mkdir -p src/assets/styles`
`touch src/index.html`
`touch src/main.ts`
`touch src/assets/styles/main.css`

### We are going to host the app using Node.js so we need to create a `server.js` file: 
`const express = require('express');`
`const port = 3000 || process.env.PORT;`
`app.engine('html', require('ejs').renderFile);`
`app.set('set engine', 'html');`
`app.set('views', 'init');`
`app.use('/', express.static('dist', {index: false}));`
`app.get('/*', (req, res) => { res.render('./index', {req, res}); });`
`app.listen(port, () => { console.log(`Listening on: http://localhost:${port}`); });`