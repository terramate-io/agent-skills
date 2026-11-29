# org-audit-logging

**Priority:** MEDIUM-HIGH  
**Category:** Organization & Workflow

## Why It Matters

Audit logs provide accountability, support troubleshooting, enable compliance, and help with security investigations. Track all infrastructure changes and who made them.

## Incorrect

```text
# No logging in place
# "Who changed the security group last week?"
# "I don't know, check with everyone on the team"

# Manual changelog
# Shared doc that nobody updates consistently
```

**Problems:**
- Can't determine who made changes
- Can't troubleshoot issues
- Compliance violations
- Security blind spots

## Correct

### Layer 1: Version Control History

```bash
# Git log shows who changed infrastructure code
git log --oneline --all -- '*.tf'

# Show changes for specific file
git log -p -- modules/networking/main.tf

# Find who introduced a specific change
git blame main.tf
```

### Layer 2: Cloud Provider Audit Logs

```hcl
# AWS CloudTrail
resource "aws_cloudtrail" "main" {
  name                          = "infrastructure-audit"
  s3_bucket_name                = aws_s3_bucket.cloudtrail.id
  include_global_service_events = true
  is_multi_region_trail         = true
  enable_log_file_validation    = true

  event_selector {
    read_write_type           = "All"
    include_management_events = true
  }
}

# GCP Cloud Audit Logs: Admin Activity logs are always on.
# Data Access logs are off by default; this enables them for all services.
resource "google_project_iam_audit_config" "all" {
  project = var.project_id
  service = "allServices"

  audit_log_config {
    log_type = "ADMIN_READ"
  }
  audit_log_config {
    log_type = "DATA_READ"
  }
  audit_log_config {
    log_type = "DATA_WRITE"
  }
}

# Azure Activity Log
resource "azurerm_monitor_diagnostic_setting" "activity_log" {
  name               = "activity-log-to-storage"
  target_resource_id = data.azurerm_subscription.current.id
  storage_account_id = azurerm_storage_account.audit.id

  enabled_log {
    category = "Administrative"
  }
  enabled_log {
    category = "Security"
  }
}
```

### Layer 3: Terraform State Changes

```hcl
# Enable versioning on state bucket
resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.terraform_state.id

  versioning_configuration {
    status = "Enabled"
  }
}

# Log access to state bucket
resource "aws_s3_bucket_logging" "state" {
  bucket = aws_s3_bucket.terraform_state.id

  target_bucket = aws_s3_bucket.logs.id
  target_prefix = "state-access-logs/"
}
```

### Layer 4: CI/CD Pipeline Logs

```yaml
# Excerpt from the steps of a GitHub Actions apply job.
# The run log records who triggered the run, the commit, and the full output.
- name: Log deployment info
  run: |
    echo "Deployer: ${{ github.actor }}"
    echo "Commit: ${{ github.sha }}"
    echo "Ref: ${{ github.ref }}"
    echo "Timestamp: $(date -u +%Y-%m-%dT%H:%M:%SZ)"

- name: Terraform Apply
  run: terraform apply -input=false tfplan
```

The CI run log and the cloud provider audit log are the audit record of an apply. Do not build one inside the configuration with `null_resource` and `local-exec`: a `timestamp()` trigger produces a change on every plan, and the file is written to the disk of a runner that is discarded.

### Centralized Logging

```hcl
# Send CloudTrail to CloudWatch Logs
resource "aws_cloudtrail" "main" {
  enable_log_file_validation = true
  # ...
  cloud_watch_logs_group_arn = "${aws_cloudwatch_log_group.cloudtrail.arn}:*"
  cloud_watch_logs_role_arn  = aws_iam_role.cloudtrail.arn
}

# The alarm needs a metric. This filter creates it from the CloudTrail log group.
resource "aws_cloudwatch_log_metric_filter" "unauthorized_api_calls" {
  name           = "unauthorized-api-calls"
  log_group_name = aws_cloudwatch_log_group.cloudtrail.name
  pattern        = "{ ($.errorCode = \"*UnauthorizedOperation\") || ($.errorCode = \"AccessDenied*\") }"

  metric_transformation {
    name      = "UnauthorizedAPICalls"
    namespace = "CloudTrailMetrics"
    value     = "1"
  }
}

# Create alerts for important events
resource "aws_cloudwatch_metric_alarm" "unauthorized_api_calls" {
  alarm_name          = "unauthorized-api-calls"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = aws_cloudwatch_log_metric_filter.unauthorized_api_calls.metric_transformation[0].name
  namespace           = aws_cloudwatch_log_metric_filter.unauthorized_api_calls.metric_transformation[0].namespace
  period              = 300
  statistic           = "Sum"
  threshold           = 0
  treat_missing_data  = "notBreaching"
  alarm_description   = "Unauthorized API calls detected"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

### Log Retention

```hcl
# Retain logs for compliance
resource "aws_cloudwatch_log_group" "terraform" {
  name              = "/terraform/deployments"
  retention_in_days = 365 # Adjust based on compliance requirements
}

resource "aws_s3_bucket_lifecycle_configuration" "audit_logs" {
  bucket = aws_s3_bucket.audit_logs.id

  rule {
    id     = "archive-old-logs"
    status = "Enabled"

    transition {
      days          = 90
      storage_class = "GLACIER"
    }

    expiration {
      days = 2555 # 7 years for compliance
    }
  }
}
```

### Query Audit Logs

```bash
# AWS CloudTrail - find who added security group ingress rules in the last 7 days
# (GNU date; on macOS use: date -u -v-7d +%Y-%m-%dT%H:%M:%SZ)
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress \
  --start-time "$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --query 'Events[].[EventTime,Username,EventName]' \
  --output table

# Find EC2 changes of the last 7 days that were made through Terraform or OpenTofu
# (write events only, selected by user agent)
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=ec2.amazonaws.com \
  --start-time "$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)" \
  --output json \
  | jq '.Events[] | select((.CloudTrailEvent | fromjson) as $e | $e.readOnly == false and (($e.userAgent // "") | test("terraform-provider-aws")))'
```

The first command finds `AuthorizeSecurityGroupIngress` only. Rules are also changed by `RevokeSecurityGroupIngress`, `AuthorizeSecurityGroupEgress`, `RevokeSecurityGroupEgress` and `ModifySecurityGroupRules`: run the lookup once per event name. Without `--start-time`, `lookup-events` pages through all 90 days at two requests per second.

`lookup-events` searches management events of the last 90 days in one Region. For older events, query the trail's S3 bucket with Athena or use CloudTrail Lake.

## Additional Context

### What to Track

| Event | Source | Retention |
|-------|--------|-----------|
| Code changes | Git | Forever |
| API calls | CloudTrail / Cloud Audit Logs / Azure Activity Log | 1-7 years |
| State changes | S3 versioning | 1 year |
| Pipeline runs | CI/CD logs | 90 days |
| Access attempts | CloudTrail | 1 year |

## References

- [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/)
- [GCP Audit Logs](https://docs.cloud.google.com/logging/docs/audit)
- [Azure Activity Logs](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log)
