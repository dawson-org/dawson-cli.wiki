**Version: v0.6.2**  

## Usage

### 0. Install

```
$ npm install -g dawson
```

#### Required `dependencies`
* `babel-polyfill`

#### Required `devDependencies`
* `babel-register`
* `babel-cli`
* `babel-plugin-transform-runtime`

Additionally, you need a `.babelrc` file, with at least the `transform-runtime` plugin:

```json
{
  "plugins": [
    "transform-runtime"
  ],
  "presets": [
    "es2017",
    "es2015"
  ]
}
```
### 1. Configuration
Create a `package.json` and set, at least, the `name` field.
```json
{
  "name": "hello-world-api"
}
```
For configuration details, see: [App Configuration](./App-Configuration) 

### 2. Code

Create an ```api.js``` file and export the functions to deploy.  
Each function *must* have an ```api``` property with at least a ```path```.  
*That's it!*

```javascript
// the path "/hello" will display the string "You are awesome"
export function index(params) {
  // you can return promises or strings.
  return '<html><body>You are awesome!</body></html>';
}
index.api = {
  path: 'hello' // no leading slash
};
```
For details about function code, see: [Function Definition](./Function-Definition)

### 3. Deploy

Export ```AWS_ACCESS_KEY_ID```, ```AWS_SECRET_ACCESS_KEY``` (or `AWS_PROFILE`) and ```AWS_REGION```, then, from your project root:

```bash
$ dawson deploy
```
*Since dawson, by default, deploys a CloudFront Distribution, the first deployment will take approximately 20 minutes.*

After invoking your functions, you can inspect the execution logs using `$ dawson log -f index`.
You must allow a couple of minutes after the first execution, to allow the Log Group to be created.

For details, see: [CLI Reference](./CLI-Reference), [User Permissions](./CLI-Reference#user-permissions)

### 4. Enjoy!
![indexFunction](http://i.imgur.com/fJd3rHC.png)

Now, learn more from `$ dawson --help` and the [Documentation](./README.md).
