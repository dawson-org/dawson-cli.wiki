**Version: v0.7.1**  

## Usage

### 0. Setup

**Create a `package.json`**  
```json
{
  "name": "helloWorld"
}
```
> You can also run `npm init`. Full configuration reference can be found in the [App Configuration](./App-Configuration) Reference

**Install the dependencies**  
```bash
$ npm install -g dawson babel-cli yarn # can be either global or local deps
$ npm install --save-dev babel-preset-env
```

**Create a `.babelrc`**  
```js
{
  "presets": [["env", { "targets": { "node": 4 }}]],
  "plugins": [] // add any plugin that you may require
}
```

