# language-no-heredoc-json

**Priority:** MEDIUM  
**Category:** Language Best Practices

## Why It Matters

A JSON or YAML document written as a heredoc string is opaque to Terraform: it is not parsed, not formatted by `terraform fmt`, and interpolated values are inserted without escaping. Build structured documents from HCL values with `jsonencode()`, `yamlencode()` or a data source such as `aws_iam_policy_document`.

## Incorrect

```hcl
resource "aws_iam_role_policy" "lambda" {
  name = "lambda-policy"
  role = aws_iam_role.lambda.id

  # Heredoc JSON: Terraform treats the document as an opaque string
  policy = <<-EOF
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": [
            "s3:GetObject",
            "s3:PutObject"
          ],
          "Resource": "arn:aws:s3:::${var.bucket_name}/*"
        }
      ]
    }
  EOF
}

resource "kubernetes_config_map_v1" "config" {
  metadata {
    name = "app-config"
  }

  # Heredoc YAML: indentation and quoting are left to the author
  data = {
    "config.yaml" = <<-EOF
      database:
        host: ${var.db_host}
        port: 5432
      logging:
        level: info
    EOF
  }
}
```

**Problems:**
- Terraform does not parse the document. A syntax error is reported only if the provider validates that argument, otherwise by the remote API during apply or by the application that reads the file
- Interpolated values are not escaped, so a quote, colon or newline in a variable breaks the document or changes its meaning
- `terraform fmt` and editors cannot format or check the structure
- Where the provider does not normalize the document (for example a ConfigMap value), whitespace changes in the string show up as resource changes in the plan

## Correct

### Use jsonencode() for JSON

```hcl
data "aws_partition" "current" {}

resource "aws_iam_role_policy" "lambda" {
  name = "lambda-policy"
  role = aws_iam_role.lambda.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:PutObject",
        ]
        Resource = "arn:${data.aws_partition.current.partition}:s3:::${var.bucket_name}/*"
      }
    ]
  })
}
```

### Use the IAM Policy Document Data Source

```hcl
data "aws_partition" "current" {}

data "aws_iam_policy_document" "lambda" {
  statement {
    effect = "Allow"
    actions = [
      "s3:GetObject",
      "s3:PutObject",
    ]
    resources = ["arn:${data.aws_partition.current.partition}:s3:::${var.bucket_name}/*"]
  }

  statement {
    effect = "Allow"
    actions = [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents",
    ]
    resources = ["arn:aws:logs:*:*:*"]
  }
}

resource "aws_iam_role_policy" "lambda" {
  name   = "lambda-policy"
  role   = aws_iam_role.lambda.id
  policy = data.aws_iam_policy_document.lambda.json
}
```

### Use yamlencode() for YAML

```hcl
resource "kubernetes_config_map_v1" "config" {
  metadata {
    name = "app-config"
  }

  data = {
    "config.yaml" = yamlencode({
      database = {
        host = var.db_host
        port = 5432
      }
      logging = {
        level = "info"
      }
    })
  }
}
```

### Use templatefile() for Text Templates

Keep longer scripts and configuration files in a separate template file. The recommended file name pattern is `*.tftpl`.

```bash
#!/bin/bash
# templates/user-data.sh.tftpl
echo "Environment: ${environment}"
echo "Region: ${region}"
dnf install -y ${packages}
```

```hcl
# main.tf
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  user_data = templatefile("${path.module}/templates/user-data.sh.tftpl", {
    environment = var.environment
    region      = var.region
    packages    = join(" ", var.packages)
  })
}
```

In a template file `${...}` and `%{...}` are template sequences. Write `$${...}` and `%%{...}` to get a literal `${...}` or `%{...}`, for example for a shell variable expansion. To produce JSON or YAML from a template, call `jsonencode()` or `yamlencode()` inside the template instead of writing the syntax by hand.

## Additional Context

### When a Heredoc Is Acceptable

Use an indented heredoc (`<<-EOT`) for multi-line text that has no structure to validate:
- Plain text such as descriptions and usage instructions
- Short shell scripts that do not justify a separate template file

```hcl
resource "aws_sns_topic" "alerts" {
  name = "alerts"
}

output "usage_instructions" {
  description = "Instructions for subscribing to alerts"
  value       = <<-EOT
    To subscribe to alerts:
    1. Go to the AWS Console
    2. Navigate to SNS
    3. Subscribe to topic: ${aws_sns_topic.alerts.arn}
  EOT
}
```

### Kubernetes Resource Names

The Kubernetes provider marks the unversioned resource names as deprecated. Use `kubernetes_config_map_v1` in place of `kubernetes_config_map`.

## References

- [jsonencode Function](https://developer.hashicorp.com/terraform/language/functions/jsonencode)
- [yamlencode Function](https://developer.hashicorp.com/terraform/language/functions/yamlencode)
- [templatefile Function](https://developer.hashicorp.com/terraform/language/functions/templatefile)
- [Strings and Templates](https://developer.hashicorp.com/terraform/language/expressions/strings)
- [aws_iam_policy_document](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document)
