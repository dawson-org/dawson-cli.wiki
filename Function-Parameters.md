**Version: v0.6.2**  


# Lambda function signature

You define functions like this: 
```js
export [async] function (event, context) {
  // ...
}
```

* If you have specified a `path` for your function, the `event` parameter will be an object with the following properties:

```js
{
  "params": {
    "querystring": {}, // parameters from the querystring
    "path": {}, // path parmeters, captured by `{}` in function `path`s
    "header": {} // some HTTP headers from the client, see below
  },
   // body: the request body (useful only for POST and PUT requests)
   //  currently, only application/json bodies will be parsed
  "body": $input.json('$'),
  "meta": {
    // expectedResponseContentType: the content-type that is expected to be returned
    //  by the function. This is used internally to wrap the returned value
    //  for the API Gateway Method Response.
    "expectedResponseContentType": "the value from myfunction.api.responseContentType property"
  },
  "stageVariables" : {
    // this will include all CloudFormation Template Outputs, as listed
    //  by `$ dawson describe`
  }
}
```
* If you **have not specified** a `path` for your function, the `event` parameter will be exactly the event object that the Lambda receives from other AWS services. If you need to access template Outputs, you can call [`describeOutputs()`](https://github.com/dawson-org/dawson-cli/blob/1ee399bad1c2346f4973d9e9960505cf5cb67567/src/libs/createIndex.js#L65) which is declared by dawson in the index file and returns a Promise which resolves to an Object (OutputKey -> OutputValue).
* `context` is Lambda's context  
  (*DO NOT call context.done, context.fail or context.succeed*)



#### Whitelisted headers

By default we set CloudFront to only [forward](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/forward-custom-headers.html) these HTTP Headers:
* `Authorization`
* `Accept`
* `Content-Type`
* `Origin`
* `Referer`
* `Access-Control-Request-Headers`
* `Access-Control-Request-Method`

This applies only if you are using the CloudFront distribution endpoint and does not apply if
you are invoking API Gateway directly or via a custom proxy.
You may add or modify whitelisted headers, see [Customizing a dawson template](./API.md#customizing-a-dawson-template).

Internally, `dawson` uses a [Passthrough Parameter-Mapping Template](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-mapping-template-reference.html) to forward request parameters, headers and body to your function.
