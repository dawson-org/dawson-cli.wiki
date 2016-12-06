
## Copy & paste snippets

```bash
npm install -g yarn
yarn add babel-polyfill # or "npm install --save" 
yarn add babel-register babel-cli babel-preset-env --dev # or "npm install --save-dev"
```
```js
// .babelrc
{
  "presets": [["env", { "node": 4 }]],
  "plugins": [] // add any plugin that you may require
}
```

## Details

Before any dawson command will successfully run you need to install the following babel dependencies and to create an appropriate `.babelrc` file.

**Required runtime `dependencies`**
* [`babel-polyfill`](https://babeljs.io/docs/usage/polyfill/)
  required at runtime to use ES2016 and ES2017 features (Array.prototype.includes and [others](https://github.com/zloirock/core-js))

**Required `devDependencies`**
* `babel-register`
  used by the dawson CLI to import your configuration files (all commands)
* `babel-cli`
  used by the compile process to build the deployment package (deploy and dev commands)
* [`babel-preset-env`](https://github.com/babel/babel-preset-env)
  used by babel to transpile the code for NodeJS 4.3 (deploy and dev commands)
* [`yarn`](https://yarnpkg.com) (as a **global** or local dependency) is used to install your dependencies during the build process (deploy and dev commands)

**Babel configuration**  
You need to create a `.babelrc` file with at least the `env` preset targeting node v4.  
Babel configuration via `package.json` is not supported yet (a PR is welcome).
