# resource-immutable

**Priority:** MEDIUM  
**Category:** Resource Organization

## Why It Matters

Immutable infrastructure replaces components rather than modifying them in-place. This makes deployments more predictable, rollbacks simpler, and eliminates configuration drift.

## Incorrect

```hcl
# Mutable instance - SSH in and modify
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"

  # Deploy by SSHing in and running commands
  provisioner "remote-exec" {
    inline = [
      "apt-get update",
      "apt-get install -y nginx",
      "systemctl start nginx"
    ]
  }
}

# Configuration drift over time:
# - Manual hotfixes applied
# - Different packages installed
# - Unknown state
```

**Problems:**
- Configuration drift between instances
- Rollbacks require complex state management
- Difficult to reproduce issues
- "Works on my machine" but not in prod

## Correct

### Immutable with AMIs/Images

```hcl
# Build immutable image with Packer
# packer/web-server.pkr.hcl
source "amazon-ebs" "web" {
  # AMI names cannot contain colons, so format the timestamp
  ami_name      = "web-server-${formatdate("YYYYMMDDhhmmss", timestamp())}"
  instance_type = "t3.micro"
  source_ami_filter {
    filters = {
      name = "ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"
    }
    owners      = ["099720109477"]
    most_recent = true
  }
  ssh_username = "ubuntu"
}

build {
  sources = ["source.amazon-ebs.web"]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx",
      "sudo systemctl enable nginx"
    ]
  }
}
```

```hcl
# Deploy immutable image
data "aws_ami" "web" {
  most_recent = true
  owners      = ["self"]

  filter {
    name   = "name"
    values = ["web-server-*"]
  }
}

resource "aws_launch_template" "web" {
  name_prefix   = "web-"
  image_id      = data.aws_ami.web.id
  instance_type = "t3.micro"

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  # No provisioners - image is already configured
}

resource "aws_autoscaling_group" "web" {
  desired_capacity    = 3
  max_size            = 6
  min_size            = 3
  vpc_zone_identifier = var.private_subnet_ids

  launch_template {
    id = aws_launch_template.web.id
    # Reference latest_version, not "$Latest": the version number changes when
    # the template changes, and that change starts the instance refresh
    version = aws_launch_template.web.latest_version
  }

  # Rolling replacement of instances when the launch template version changes
  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
    }
  }
}
```

With `version = "$Latest"` the Auto Scaling group configuration does not change when the launch template changes, so no instance refresh starts and running instances keep the old image.

`most_recent = true` selects whichever matching AMI is the latest at plan time. To control when a new image rolls out, pass the AMI ID as a variable instead of looking it up.

### Immutable with Containers

Build and push the image in CI. Terraform only references the resulting tag or digest; it does not run `docker build` through a provisioner.

```hcl
# Deploy immutable container
resource "aws_ecs_task_definition" "app" {
  family = "app"

  container_definitions = jsonencode([{
    name  = "app"
    image = "${var.ecr_repo}:${var.app_version}" # Specific version or digest, not :latest
    # ...
  }])
}

resource "aws_ecs_service" "app" {
  name            = "app"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.app.arn
  desired_count   = 3

  # Rolling deployment: start new tasks before stopping old ones
  deployment_maximum_percent         = 200
  deployment_minimum_healthy_percent = 100

  # Roll back to the last working task definition if the deployment fails
  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }
}
```

### Blue-Green Deployments

```hcl
variable "active_color" {
  type        = string
  description = "Currently active deployment (blue or green)"
  default     = "blue"

  validation {
    condition     = contains(["blue", "green"], var.active_color)
    error_message = "active_color must be blue or green."
  }
}

resource "aws_launch_template" "blue" {
  name_prefix = "blue-"
  image_id    = var.blue_ami_id
  # ...

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }
}

resource "aws_launch_template" "green" {
  name_prefix = "green-"
  image_id    = var.green_ami_id
  # ...

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }
}

resource "aws_lb_target_group" "blue" {
  name = "blue-tg"
  # ...
}

resource "aws_lb_target_group" "green" {
  name = "green-tg"
  # ...
}

# Switch traffic by changing active color
resource "aws_lb_listener_rule" "app" {
  listener_arn = aws_lb_listener.front_end.arn

  action {
    type             = "forward"
    target_group_arn = var.active_color == "blue" ? aws_lb_target_group.blue.arn : aws_lb_target_group.green.arn
  }

  condition {
    path_pattern {
      values = ["/*"]
    }
  }
}
```

### Lifecycle Rules for Immutability

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  user_data     = file("${path.module}/user-data.sh")

  # Replace the instance when user data changes instead of a stop/start
  user_data_replace_on_change = true

  lifecycle {
    # Create the new instance before destroying the old one
    create_before_destroy = true
  }
}
```

Changing `ami` already replaces the instance, so it needs no extra trigger. `create_before_destroy` only changes the order of the two operations; moving traffic to the new instance still needs a load balancer or a DNS change.

### When Mutable is Acceptable

Some resources are inherently stateful:

```hcl
# Databases - protect and modify in place, do not replace
resource "aws_db_instance" "main" {
  identifier        = "mydb"
  storage_encrypted = true
  # ...

  # RDS stores and rotates the master password in Secrets Manager,
  # so no password appears in the configuration or in the state
  manage_master_user_password = true
  deletion_protection         = true

  lifecycle {
    prevent_destroy = true # Don't accidentally delete
  }
}

# Use snapshots for "immutable-like" database updates
resource "aws_db_instance" "restored" {
  identifier          = "mydb-restored"
  snapshot_identifier = var.restore_from_snapshot # Deploy from snapshot
  # ...
}
```

## Immutability Spectrum

| Level | Description | Example |
|-------|-------------|---------|
| Fully mutable | Modify in place | SSH and edit configs |
| Config management | Automated in-place updates | Ansible/Chef runs |
| Immutable images | Replace, don't modify | AMIs, Docker images |
| Immutable infra | Replace entire stacks | Blue-green, canary |

## References

- [HashiCorp Packer](https://developer.hashicorp.com/packer)
- [Immutable Server](https://martinfowler.com/bliki/ImmutableServer.html)
- [Blue-Green Deployments](https://martinfowler.com/bliki/BlueGreenDeployment.html)
