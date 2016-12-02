**Version: v0.6.2**  

Function Definition
===================

You must have an `api.js` file in your app's root folder, this file must at least export a function.  
Each function must also have an `api` property which defines Lambda's behaviour (see the [documentation](./Function-Configuration)).  

### Return value
A function can return:
* a `string` which is rendered as the HTTP response
* an `object`, if `responseContentType === "application/json"`, which is JSON.stringified and rendered as the HTTP response
* a `Promise` which fulfills with any of the previous values  
  *(you can declare your function as `async` and use `await` in it if you add `babel-preset-es2017` and `babel-plugin-transform-runtime` to your `.babelrc`)*

### Responding with Errors
A function can throw an `Error` or reject a `Promise` with an Error. All Errors will be hidden from the HTTP Client, which will see a generic HTTP 500 error, unless you customize your errors as described in the next paragraph.

Instead of `throw new Error('I wanted to throw a 403 error')` you could write:
```js
throw new Error(JSON.stringify({
  httpStatus: 403,
  response: 'I am throwing a 403 error'
}));
// Note that the Error constructor accepts just a String as first argument,
// so you need to use JSON.stringify.
```
which sets the following behaviour:
* the specified HTTP Status Code will be set on the response
* if `responseContentType === "application/json"`, the whole error payload is JSON.stringified and returned as the HTTP response
* in all other cases, the `response` property is returned as the HTTP response

Currently, dawson supports the following httpStatus codes: 400, 403, 404, 500.

### Responding with a Redirect
See the `redirects` property in the [Function Configuration Reference](./Function-Configuration#redirects).


## Topics
- [Basic Function](#basic-function)
- [Async Function](#async-function)
- [Returning JSON](#returning-json)
- [Using async/await](#using-asyncawait)

### Basic function

```js
export function index (params) {
  console.log('Called with', params)
  return '<html><body><marquee>I love Marquees</marquee></body></html>'
}
index.api = {
  path: ''
}
```

### Async function

```js
export function fetchAsync (params) {
  return new Promise((resolve, reject) => {
    // ...
    resolve('<html><body><center>Bar Baz</center></body></html>')
  })
}
fetchAsync.api = {
  path: '/fetchSomething'
}
```

### Returning JSON

```js
export function fetchMe (params) {
  return {
    my: 'data'
  }
}
fetchMe.api = {
  path: '/fetchMyJSON',
  responseContentType: 'application/json'
}
```

### Creating an Event Handler Function

```js
export async function handlerEvent (event) {
  console.log('Records received from DynamoDB/S3/Kinesis...', event.Records)
  return 'OK' // this is not needed
}
handlerEvent.api = {
  path: false,
  isEventHandler: true, // this option will remove all the wrapping and unwrapping specific to the API Gateway integration
}
```


### Using async/await

```js
export async function listProjects(event) {
  // get a Physical name from CloudFormation's Outputs
  const tableName = event.stageVariables.MyProjects;

  // scan this table
  const response = await dynamodb.scan({
    TableName: tableName,
  }).promise();

  // set responseContentType below
  // and just return a plain object
  return {
    projects: response.Items,
  };
}
listProjects.api = {
  path: 'projects',
  responseContentType: 'application/json',
  policyStatements: [{
    Effect: "Allow",
    Action: ["dynamodb:Scan"],
    Resource: "*", // your ARN here (see the examples)
  }],
};
```