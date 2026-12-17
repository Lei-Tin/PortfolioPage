---
title: "AWS Cloud Development Kit"
excerpt: "I added support for encrypting Amazon EventBridge archives with customer managed AWS KMS keys."
collection: open_source
language: "AWS - TypeScript, Amazon EventBridge, AWS KMS, AWS CDK"
github_repo: "aws/aws-cdk"
---

I did this as an extra project during my AWS Internship (on top of my assigned project)! The repository is available here: [https://github.com/aws/aws-cdk](https://github.com/aws/aws-cdk). 

Amazon EventBridge already let developers encrypt archives with their own AWS KMS keys via CloudFormation, or our direct API calls, but the AWS CDK `Archive` construct had no way to specify one or to use one.

So, to close this gap, I implemented the `kmsKey` property for EventBridge Archives when used with CDK! And wrote unit and integration tests to ensure that this interface now aligns completely with our EventBridge APIs. 

The AWS CDK team merged [my pull request](https://github.com/aws/aws-cdk/pull/35253) on basically the last week of my internship lol. 
