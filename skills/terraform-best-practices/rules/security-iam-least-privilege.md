# security-iam-least-privilege

**Priority:** CRITICAL  
**Category:** Security Best Practices

## Why It Matters

Overly permissive IAM policies increase blast radius when credentials are compromised. Always grant the minimum permissions required for a resource to function.

## Incorrect

```hcl
resource "aws_iam_role_policy" "lambda_policy" {
  name = "lambda-policy"
  role = aws_iam_role.lambda.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = "*"
        Resource = "*"
      }
    ]
  })
}
```

**Problem:** Lambda has full access to all AWS services. A compromise gives attacker complete control.

## Correct

```hcl
# Terraform creates the log group, so the function does not need logs:CreateLogGroup
resource "aws_cloudwatch_log_group" "lambda" {
  name              = "/aws/lambda/${var.function_name}"
  retention_in_days = 30
}

resource "aws_iam_role_policy" "lambda_policy" {
  name = "lambda-policy"
  role = aws_iam_role.lambda.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid      = "ListDataBucket"
        Effect   = "Allow"
        Action   = ["s3:ListBucket"]
        Resource = aws_s3_bucket.data.arn
      },
      {
        Sid      = "ReadDataObjects"
        Effect   = "Allow"
        Action   = ["s3:GetObject"]
        Resource = "${aws_s3_bucket.data.arn}/*"
      },
      {
        Sid      = "WriteToSQSQueue"
        Effect   = "Allow"
        Action   = ["sqs:SendMessage"]
        Resource = aws_sqs_queue.notifications.arn
      },
      {
        Sid    = "WriteLogs"
        Effect = "Allow"
        Action = [
          "logs:CreateLogStream",
          "logs:PutLogEvents"
        ]
        Resource = "${aws_cloudwatch_log_group.lambda.arn}:*"
      }
    ]
  })
}
```

### Best Practices

1. **Specific actions** - List exact API actions needed
2. **Specific resources** - Reference exact ARNs, not wildcards
3. **Use conditions** - Add conditions where applicable
4. **Separate statements** - Group by purpose with Sid
5. **Regular audits** - Review permissions periodically, for example with IAM Access Analyzer

## Additional Context

### Building ARNs

Prefer the `arn` attribute of a resource that the configuration manages, as in the example above. When the target is not managed in the same configuration, build the ARN from data sources instead of using wildcards for region and account:

```hcl
data "aws_caller_identity" "current" {}
data "aws_partition" "current" {}
data "aws_region" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id
  partition  = data.aws_partition.current.partition
  region     = data.aws_region.current.region # AWS provider 6.0 or later, "name" is deprecated
}

resource "aws_iam_role_policy" "table_access" {
  name = "table-access"
  role = aws_iam_role.app.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["dynamodb:GetItem", "dynamodb:PutItem"]
        Resource = "arn:${local.partition}:dynamodb:${local.region}:${local.account_id}:table/${var.table_name}"
      }
    ]
  })
}
```

## References

- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [aws_iam_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy)
