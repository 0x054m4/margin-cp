# Live AWS deployment

Deployed on 21 November 2026 in `us-east-1`, using the local AWS CLI profile `margin`.

- Website: https://d21kijacbodwl6.cloudfront.net
- REST API: https://qxmrpfw256.execute-api.us-east-1.amazonaws.com/prod
- Application CloudFormation stack: `margin`
- Packaging CloudFormation stack: `margin-artifacts`

| Requested service | Deployed resource / purpose |
| --- | --- |
| Amazon S3 | `margin-webbucket-tmqp7zmvcmrb` for the native frontend; `margin-coversbucket-cu99fr8zjyf9` for private covers |
| Amazon CloudFront | `E1WGBG2H9IURUJ`, serving the frontend over HTTPS with Origin Access Control |
| Amazon Cognito | User pool `us-east-1_xbV2ShYbQ`; public app client `3acm778j965uihfnpk524vn6ll` |
| Amazon API Gateway | REST API `qxmrpfw256`, stage `prod`, with Cognito authorizer |
| AWS Lambda | `margin-ApiFunction-GuvnteWkx0fC`, Express on Node.js 22 / arm64 |
| Amazon DynamoDB | `margin-LibraryTable-5X6X6HD5UNGD`, private per-reader records with point-in-time recovery |

The deployment also uses a private S3 packaging bucket, an IAM execution role, CloudFormation and CloudWatch logs as supporting infrastructure. Resource names and Cognito client IDs are public configuration identifiers, not credentials.
