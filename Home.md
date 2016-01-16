## NYT Deployment

Troubleshooting and developing the lambda function for The New York Times.

### Building gems

As long as your repository is under the `newsdev` GitHub account, and your gem is named in parallel with your repository, building a gem should be as simple as tagging a new version:

``` bash
# The 'v' is important
git tag vX.X.X
git push --tags
```

You should get an email confirming the build within a minute. If you do not, you can look at the lambda function's logs with the link below, or reach out to Michael.

### Updating lambda code

You can use the `make update` task built into the repo, but you will need to set two environmental variables while running them.

```bash
export s3_bucket=gems.newsdev.net
export lambda_function_name=github-events
make update
```

### Lay of the land

* [GitHub Webhook](https://github.com/organizations/newsdev/settings/hooks/6386375). This webhook should fire on every **create** action for a branch or tag on every `newsdev` repository. This means you do not have to set up a webhook for every gem individually. Note: you must be an owner of the `newsdev` organization to view this webhook. This webhook hits a public AWS API Gateway endpoint that routes traffic to the lambda function.
* [API Gateway](https://console.aws.amazon.com/apigateway/home?region=us-east-1#/restapis/z9nz846nsf/resources/1euv94). The `POST` method on `/tags` is set to route traffic to the appropriate lambda function.
* [Lambda function: github-events](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions/github-events). [Logs](https://console.aws.amazon.com/cloudwatch/home?#logStream:group=%252Faws%252Flambda%252Fgithub-events).
* [IAM Role: LambdaGemRole](https://console.aws.amazon.com/iam/home?#roles/LambdaGemRole). These IAM credentials allow the lambda function to access the `gems.newsdev.net` S3 bucket.