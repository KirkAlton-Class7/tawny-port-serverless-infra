# Security

## Security Model

Route domains separate trust models: Cellar uses Auth0 M2M bearer tokens, Table redirects browser users to Cognito Hosted UI, and Chalice validates HttpOnly cookie sessions against DynamoDB.

## Observed Security-Relevant Services

- Amazon Cognito
- Amazon API Gateway
- AWS Lambda
- Amazon CloudWatch
- Amazon DynamoDB
- Amazon EventBridge
- AWS IAM

## Risks

- Repository scan found local/generated artifacts that can become source-control or security concerns if tracked.

## Notes

Prior knowledge should assist security review, but live cloud configuration and deployment state still require direct validation before operational conclusions.
