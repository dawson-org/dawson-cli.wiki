**Version: v0.7.1**  

App Configuration
=================

You can configure your app using the `package.json` file as described in this page.

```js
{
  "name": "app-name", // required and unique in an AWS Account
  "dependencies": {},
  "devDependencies": {},
  "dawson": {
    "ignore": [
      "frontend"
    ],
    "route53": {
      "default": "Z187MLBSXQKXXX"
    },
    "cloudfront": {
      "default": true
    },
    "cloudfrontRootOrigin": "api"
  }
}
```

You must set at least the **`name`** field in your `package.json`; this `name` will be used as a prefix for all the `CloudFormation` stacks and must be unique in a given AWS account. It's not possible to change the `name` after you have deployed your app.

Optionally, you can define a `dawson` property, as an object with the following properties:

* **pre-deploy** (string): a command to execute before starting the deployment. If command exits with status <> 0, the deployment is aborted.
* **post-deploy** (string): a command to run after the deployment has been successfully completed.
* **ignore** (list of strings): a list of partial paths to ignore when compiling, when zipping the bundle and when watching files for changes. **Do not** specify `node_modules` here, it is already ignored as needed. Paths should be relative to the project root.
* **cloudfront** (object: string -> string|boolean, defaults to `{}`): an object which maps app stages to domain names.  
  Please keep in mind that updating/creating/deleting CloudFront distributions will take approximately 20 minutes.  
  *Example:*
  ```json
{ "default": "myapp123.com", "test": true, "dev": false }
  ```
  * If `false`, no CloudFront Distribution will be created for that stage.  
  * If `"string"` (a valid domain name), a CloudFront Distribution will be created and `"string"` will be set as a custom domain name (or [Alias (CNAME)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/CNAMEs.html)). The CNAME that you specify must be globally unique in AWS. If the CNAME specified here is already in use the deployment will fail. An SSL/TLS certificate might be requested for this domain, *see below for details*.
  * If `true` (this is the predefined behaviour for stages not specified here), a CloudFront Distribution will be created, without any Alias (CNAME).  


* **route53** (object: string -> string, defaults to `{}`): an object which maps app stages to Route53 Hosted Zone IDs, e.g.:
  ```json
{ "default": "Z187MLBSXQKXXX" }
  ```
  If an Hosted Zone ID is specified, the record corresponding to the CloudFront Alias (CNAME) is created (as an `A` `ALIAS` to the CloudFront distribution).  
  *Please note that the Route53 Hosted Zone must be an Alias' ancestor.*

* **cloudfrontRootOrigin** (either `"assets"` or `"api"`, defaults to `"api"`):  
  This option controls the [behaviour](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-values-specify.html#DownloadDistValuesCacheBehavior) of the CloudFront distribution and the development proxy.
  * if `"assets"` (typically for Single Page Apps), all requests are served using the S3 Assets Bucket contents, except requests starting with `/prod` which are forwarded to your APIs.
  * if `"api"` (typically for pure APIs or Server-Rendered pages), all requests are forwarded to your APIs, except requests starting with `/assets` which are served using the S3 Assets Bucket contents.

  When forwarding requests to the S3 Assets Bucket, the `/assets` prefix will not be stripped: you need to have an `assets` folder at top level in your bucket. At the opposite, when forwarding requests to your API, the `/prod` prefix will be stripped (because it references API Gateway's Stage).  
  On startup, the development proxy prints these mappings so you can check that you've properly configured everything.

### SSL/TLS Certificates

If you specify a custom domain (Alias, CNAME) in the cloudfront property, the following behaviour will apply:

1. dawson searches for certificates that are valid for the custom domain specified for the current stage
2. if a certificate is found, it will be associated to this Distribution and the deployment continues
3. if no valid certificate is found, a new SSL/TLS certificate will be requested and the deployment will be aborted. Instructions for certificate validation will be printed to the console; usually, domain contacts and some admin e-mail accounts will receive an email with a validation link. You can find more information on the validation process in the [Validate Domain Ownership](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-validate.html) page.

If you don't want to request an SSL/TLS certificate you can specify the --skip-acm flag with every deploy command. Please be aware that specifying the --skip-acm flag when a certificate has been already requested and attached to a CloudFront Distribution will result in such certificate to be disassociated from the Distribution.

**Notes on the current implementation**  
- dawson does not manage AWS ACM Certificates via CloudFormation due to an AWS Region limitation
- AWS ACM Certificates for CloudFormation will be created in the us-east-1
- dawson never deletes AWS ACM Certificates and won't request a new certificate if a valid one is found


