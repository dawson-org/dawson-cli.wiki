# Definition of Lambda functions in `api.js`

You must have an `api.js` file in the folder where you will run `dawson`. This file may use ES2017 and must, at least, export a function.


- [Basic Function](#basic-function)
- [Async Function](#async-function)
- [Returning JSON](#returing-json)
- [Using async/await](#using-async/await)

## Basic function

```js
export function index (params) {
  console.log('Called with', params)
  return '<html><body><marquee>I love Marquees</marquee></body></html>'
}
index.api = {
  path: ''
}
```

## Async function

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

## Returning JSON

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

## Creating an Event Handler Function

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


## Using async/await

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

For `api` property reference, see [Function property reference](#function-property-reference).
For function params reference, see [Lambda parameters reference](#lambda parameters-reference).
