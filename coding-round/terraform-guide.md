# Terraform: Plan and Write Production Code, From Basic to Advanced

A practical guide for engineers who must **design**, **write** and **explain** Terraform, including in a coding interview. Every code block is followed by a table that explains each block, argument and expression.

> **Assumptions:** Terraform 1.9 or newer, AWS provider `~> 5.0`, examples in `ap-south-1`. The language concepts are identical for Azure and GCP. Only resource names change. Replace names such as `acme` with your own.

---

## Table of Contents

1. [Plan before you write](#1-plan-before-you-write)
2. [The mental model (how Terraform really works)](#2-the-mental-model-how-terraform-really-works)
3. [HCL syntax in 10 minutes](#3-hcl-syntax-in-10-minutes)
4. [Level 1 – Your first configuration](#4-level-1--your-first-configuration)
5. [Level 2 – Variables, locals, outputs, data sources](#5-level-2--variables-locals-outputs-data-sources)
6. [Level 3 – Meta-arguments and expressions](#6-level-3--meta-arguments-and-expressions)
7. [Level 4 – State, backends and refactoring](#7-level-4--state-backends-and-refactoring)
8. [Level 5 – Modules](#8-level-5--modules)
9. [Level 6 – Advanced techniques](#9-level-6--advanced-techniques)
10. [Project layout for multiple environments](#10-project-layout-for-multiple-environments)
11. [Quality, security and CI/CD](#11-quality-security-and-cicd)
12. [Interview preparation](#12-interview-preparation)
13. [Troubleshooting and cheatsheet](#13-troubleshooting-and-cheatsheet)

---

## 1. Plan before you write

Experienced engineers spend more time on structure than on syntax. The structure is hard to change later, because it decides your state layout and blast radius. Work through these steps first.

### 1.1 The planning workflow

| Step | Question to answer | Output |
|---|---|---|
| 1. Requirements | What must exist, and what are the non-functional needs (HA, compliance, cost, RTO/RPO)? | A short list of resources and constraints |
| 2. Architecture | Which components, and how do they depend on each other? | A diagram or dependency list |
| 3. Boundaries | What changes together, and at what speed? | A split into **stacks** (root modules) |
| 4. State strategy | Where is state stored, who can write it, how is it locked? | Backend design, one state per stack and environment |
| 5. Interfaces | What does each stack or module take in and give out? | `variables` and `outputs` tables |
| 6. Environments | How do dev, staging and prod differ? | Layout and variable files |
| 7. Security | Credentials, secrets, IAM, encryption, tagging | Least-privilege roles, no secrets in code |
| 8. Delivery | Who runs plan and apply, and with what review? | CI/CD pipeline and approval gates |

### 1.2 Splitting into stacks (blast radius)

A **stack** is one root module with one state file. Split by **rate of change** and **ownership**, so a mistake in one area cannot damage another.

```
Slow-changing, high blast radius          Fast-changing, low blast radius
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ 01-bootstrap │ → │ 02-network   │ → │ 03-data      │ → │ 04-app       │
│ state bucket │   │ VPC, subnets │   │ RDS, caches  │   │ ECS/EC2, ALB │
│ IAM, org     │   │ routing      │   │              │   │ deployed     │
└──────────────┘   └──────────────┘   └──────────────┘   │ often        │
                                                         └──────────────┘
```

Rules of thumb:

- One state file for the whole company is **too big**: slow plans, lock contention and a huge blast radius.
- One state per tiny resource is **too small**: cross-stack wiring gets painful.
- Share data between stacks through **outputs**, `data` sources or SSM Parameter Store, not by copying IDs by hand.

### 1.3 A one-page design template

Write this before you write any HCL:

```
Stack:        network
Purpose:      VPC with public/private subnets across 2-3 AZs
Owner:        platform team
Environments: dev, staging, prod
State:        s3://acme-tfstate-<env>/network/terraform.tfstate (locked, encrypted, versioned)
Inputs:       env, vpc_cidr, az_count, enable_nat_gateway
Outputs:      vpc_id, public_subnet_ids, private_subnet_ids
Depends on:   bootstrap (state bucket, deploy role)
Consumed by:  data, app stacks
Naming:       <org>-<env>-<component>   e.g. acme-prod-vpc
Tags:         Environment, Owner, CostCenter, ManagedBy=terraform
Risks:        CIDR overlap, NAT cost in dev, destroying a shared VPC
```

### 1.4 Naming, tagging and conventions

| Convention | Why |
|---|---|
| Resource label `this` for the single main resource in a module (`aws_vpc.this`) | Predictable references. The label is not the cloud name. |
| `snake_case` for labels, variables and outputs | Community standard |
| Names carry environment: `${var.env}-...` | Avoid collisions, ease cost tracking |
| `default_tags` on the provider | Every resource gets mandatory tags, so none are forgotten |
| One concern per file: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `locals.tf`, `data.tf` | Readability. Terraform itself loads all `*.tf` files in a directory, regardless of the names. |

---

## 2. The mental model (how Terraform really works)

Terraform is **declarative** and **graph-based**. You describe the desired end state. Terraform compares it with reality and computes the actions needed.

```
        ┌────────────┐   read    ┌─────────────┐
 *.tf → │  Terraform │ ────────→ │  State file │  (what Terraform believes exists)
        │    Core    │           └─────────────┘
        └─────┬──────┘
              │ gRPC (plugin protocol)
        ┌─────▼──────┐  API calls  ┌───────────────┐
        │  Provider  │ ──────────→ │ AWS / Azure / │  (what really exists)
        │ (aws, ...) │             │ GCP / K8s ... │
        └────────────┘             └───────────────┘
```

### 2.1 The three inputs of every plan

| Input | Source |
|---|---|
| **Configuration** | Your `.tf` files, the desired state |
| **State** | The record of resources Terraform created and their attributes |
| **Real infrastructure** | Read through the provider during refresh |

### 2.2 What `plan` and `apply` actually do

1. **Initialize** (`init`): download providers and modules, configure the backend.
2. **Refresh**: query real infrastructure and update the in-memory state.
3. **Build the dependency graph**: a directed acyclic graph (DAG) of resources, data sources, variables and outputs. Edges come from **references** between objects.
4. **Diff**: for each resource, compare the desired configuration with the state. The result is one of `create`, `update in-place`, `destroy and re-create` (replace), `destroy` or `no-op`.
5. **Walk the graph**: independent nodes run **in parallel** (default 10). Dependent nodes wait.
6. **Apply** performs the CRUD calls and writes the new state after each step.

### 2.3 Implicit and explicit dependencies

```hcl
resource "aws_subnet" "a" {
  vpc_id = aws_vpc.main.id # implicit: Terraform sees the reference
}
```

A reference creates an edge, so `aws_vpc.main` is created first. Use `depends_on` only for a **hidden** dependency that no attribute reference shows (for example an IAM policy that must exist before an instance starts).

### 2.4 Key vocabulary

| Term | Meaning |
|---|---|
| **Root module** | The directory where you run `terraform`. It is the entry point. |
| **Child module** | A directory called with a `module` block. |
| **Provider** | A plugin that talks to one API (AWS, Azure, Kubernetes, GitHub). |
| **Resource** | An infrastructure object that Terraform manages (create, update, delete). |
| **Data source** | A **read-only** lookup of something that already exists. |
| **State** | JSON mapping each resource address to its real-world ID and attributes. |
| **Known after apply** | A value only the cloud can supply (ID, ARN). It cannot be used where Terraform needs a value at plan time (for example in `for_each` keys). |
| **Drift** | A difference between state or config and the real world, caused by manual changes. |
| **Idempotent** | Applying the same config twice changes nothing the second time. |
| **ForceNew** | An argument that cannot be changed in place, so changing it destroys and re-creates the resource (shown as `-/+` or `forces replacement` in the plan). |

### 2.5 The core workflow

```bash
terraform fmt -recursive       # canonical formatting
terraform init                 # providers, modules, backend (re-run after changing any of them)
terraform validate             # syntax and internal consistency, no API calls
terraform plan -out=tfplan     # show the changes and save the exact plan
terraform apply tfplan         # apply exactly what was reviewed
terraform destroy              # remove everything in this state
```

| Command | Notes |
|---|---|
| `init` | Creates `.terraform/` and `.terraform.lock.hcl` (provider hashes). Commit the lock file, but not `.terraform/`. |
| `plan -out` | A saved plan guarantees that **what you reviewed is what you apply**. This is the standard in CI. |
| `apply` without a plan | Computes a fresh plan and asks for confirmation. |
| `-target` | Limits the operation to some resources. It is an emergency tool, not a workflow. |
| `-refresh-only` | Updates state to match reality, with no config changes. Useful for drift. |

---

## 3. HCL syntax in 10 minutes

HCL (HashiCorp Configuration Language) has **blocks**, **arguments** and **expressions**.

```hcl
resource "aws_s3_bucket" "logs" { # block type, then labels, then a body in { }
  bucket = "acme-logs-${var.env}" # argument: name = expression

  tags = { # an object (map) value
    Environment = var.env
  }

  lifecycle { # a nested block
    prevent_destroy = true
  }
}
```

| Element | Technical meaning |
|---|---|
| **Block** | `type "label1" "label2" { body }`. The number of labels depends on the block type: `resource` takes 2, `variable` takes 1, `terraform` takes 0. |
| **Argument** | `name = expression`. It assigns a value. |
| **Nested block** | A block inside a block (`lifecycle`, `ingress`). It is **not** `=`. Writing `ingress = {...}` is a different thing from `ingress {...}`. |
| **Address** | The unique path of an object: `aws_s3_bucket.logs`, `module.vpc.aws_vpc.this`, `aws_subnet.private["a"]`, `aws_instance.web[0]`. |
| **Comments** | `#` or `//` for a line, `/* ... */` for a block |
| **Interpolation** | `"text-${var.env}"` inside strings. Do not write `"${var.env}"` alone, just use `var.env`. |
| **Heredoc** | `<<-EOT ... EOT` for multi-line text (`-` strips common indentation) |

### 3.1 Types

| Kind | Type | Example |
|---|---|---|
| Primitive | `string`, `number`, `bool` | `"a"`, `3`, `true` |
| Collection | `list(T)` ordered, `set(T)` unique and unordered, `map(T)` string keys | `["a","b"]`, `toset([...])`, `{ a = 1 }` |
| Structural | `object({...})` fixed named attributes, `tuple([...])` fixed positions | `{ name = "x", port = 80 }` |
| Special | `any`, `null` | |

Terraform converts types automatically where it can (`"5"` to `5`). The difference between **map** (all values the same type) and **object** (each attribute has its own type) matters, and it is a frequent interview question.

### 3.2 References

| Reference | Meaning |
|---|---|
| `var.name` | Input variable |
| `local.name` | Local value |
| `aws_vpc.main.id` | Attribute of a managed resource |
| `data.aws_ami.al2023.id` | Attribute of a data source |
| `module.vpc.vpc_id` | Output of a child module |
| `each.key`, `each.value` | Current element inside `for_each` |
| `count.index` | Current index inside `count` |
| `path.module`, `path.root`, `path.cwd` | File system paths |
| `terraform.workspace` | Current workspace name |

### 3.3 Operators and common functions

```hcl
locals {
  is_prod   = var.env == "prod"                             # comparison
  replicas  = local.is_prod ? 3 : 1                         # conditional (ternary)
  name      = lower("${var.org}-${var.env}")                # string functions
  all_tags  = merge(var.common_tags, { Name = local.name }) # merge maps
  first_az  = element(var.azs, 0)                           # list access
  subnet    = cidrsubnet("10.0.0.0/16", 8, 1)               # => 10.0.1.0/24
  has_key   = contains(keys(var.config), "port")            # membership
  safe_port = try(var.config.port, 80)                      # fallback on error
  cleaned   = compact(["a", "", "b"])                       # drop empty strings
  joined    = join(",", var.azs)
}
```

| Function group | Examples |
|---|---|
| String | `lower`, `upper`, `format`, `replace`, `split`, `join`, `trimsuffix`, `regex` |
| Collection | `length`, `merge`, `concat`, `flatten`, `lookup`, `keys`, `values`, `toset`, `zipmap`, `distinct`, `slice` |
| Numeric | `min`, `max`, `ceil`, `floor` |
| Encoding | `jsonencode`, `jsondecode`, `base64encode`, `yamlencode` |
| File | `file`, `templatefile`, `fileexists` |
| Network | `cidrsubnet`, `cidrhost`, `cidrnetmask` |
| Type and error handling | `try`, `can`, `coalesce`, `tostring`, `tonumber` |
| Hash and ID | `md5`, `sha256`, `uuid` (avoid, because it changes on every plan) |

Test any expression interactively with `terraform console`.

---

## 4. Level 1 – Your first configuration

Goal: one security group and one EC2 instance. Three files in one directory: `versions.tf`, `main.tf`, `outputs.tf`.

### 4.1 `versions.tf`: pin everything

```hcl
terraform {
  required_version = ">= 1.9.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      ManagedBy = "terraform"
      Project   = "acme-web"
    }
  }
}
```

| Block or argument | Technical explanation |
|---|---|
| `terraform { }` | Settings about Terraform itself. It cannot reference variables. |
| `required_version` | The allowed Terraform CLI versions. The run fails fast with a clear message if the CLI is outside the range. |
| `required_providers` | Declares which plugins this module needs. It is a map keyed by the **local name** (`aws`). |
| `source` | Registry address `[hostname/]namespace/type`. `hashicorp/aws` means `registry.terraform.io/hashicorp/aws`. |
| `version = "~> 5.0"` | **Pessimistic constraint**: `>= 5.0, < 6.0`. It allows minor and patch updates but blocks major (breaking) ones. `~> 5.4.1` means `>= 5.4.1, < 5.5.0`. |
| `provider "aws" { }` | Configures the plugin instance: region, credentials source, endpoints. A **configuration**, not a resource. |
| `region` | Where resources are created. Credentials are normally not written here. They come from environment variables, a shared profile, SSO or an assumed role. |
| `default_tags` | Tags merged into every taggable resource this provider creates. This enforces tagging without repeating it. |
| `.terraform.lock.hcl` | Created by `init`. It records the exact provider versions and checksums, so everyone and CI use identical binaries. |

### 4.2 `main.tf`: resources and a data source

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

data "aws_vpc" "default" {
  default = true
}

resource "aws_security_group" "web" {
  name        = "acme-web-sg"
  description = "Allow HTTP in, everything out"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.al2023.id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]

  tags = {
    Name = "acme-web"
  }
}
```

| Block or argument | Technical explanation |
|---|---|
| `data "aws_ami" "al2023"` | A **read-only** query. It is resolved during plan and creates nothing. Address: `data.aws_ami.al2023`. |
| `most_recent`, `owners`, `filter` | Query parameters of the data source. `owners` limits the search to trusted publishers, which is also a supply-chain safety measure. |
| `data "aws_vpc" "default"` | Looks up the account's default VPC rather than creating one. |
| `resource "aws_security_group" "web"` | Type `aws_security_group` (provider prefix `aws_` selects the provider), local label `web`. The pair forms the address `aws_security_group.web`. |
| `vpc_id = data.aws_vpc.default.id` | A reference. It creates a graph edge and means "read the VPC first". |
| `ingress { }` / `egress { }` | **Nested blocks** (repeatable). Each one is one rule. |
| `protocol = "-1"` | AWS meaning for "all protocols". With `-1` the ports must be `0`. |
| `aws_instance.web` | The EC2 instance. Changing `ami` forces replacement. Changing `instance_type` is an in-place stop/start update. |
| `vpc_security_group_ids = [aws_security_group.web.id]` | The attribute is only known after the security group exists. It makes the instance wait for the SG. |
| `tags.Name` | Merged with `default_tags`. Resource-level tags win on conflict. |

### 4.3 `outputs.tf`

```hcl
output "instance_id" {
  description = "ID of the web instance"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "Public IP of the web instance"
  value       = aws_instance.web.public_ip
}
```

| Block or argument | Technical explanation |
|---|---|
| `output` | Exposes a value after apply, and to a parent module or another stack. |
| `value` | Any expression. |
| `description` | Documentation (shown in the registry and `terraform-docs`). Always add one. |
| `sensitive = true` (not shown) | Hides the value in CLI output. It is **still stored in state in plain text**. |

### 4.4 Run it

```bash
terraform init
terraform plan -out=tfplan
terraform apply tfplan
terraform output public_ip
terraform destroy
```

Reading plan symbols:

| Symbol | Meaning |
|---|---|
| `+` | create |
| `~` | update in place |
| `-` | destroy |
| `-/+` | destroy then create (replacement) |
| `+/-` | create then destroy (with `create_before_destroy`) |
| `<=` | data source read |
| `(known after apply)` | the value is not available until the real object exists |

**Always read the summary line** (`Plan: 2 to add, 1 to change, 1 to destroy`). A surprise destroy is the most important thing to catch.

---

## 5. Level 2 – Variables, locals, outputs, data sources

Make the Level 1 code reusable. Split inputs, derived values and outputs.

### 5.1 `variables.tf`

```hcl
variable "env" {
  description = "Deployment environment"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.env)
    error_message = "env must be one of: dev, staging, prod."
  }
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "allowed_cidrs" {
  description = "CIDR blocks allowed to reach the web port"
  type        = list(string)
  default     = []
}

variable "tags" {
  description = "Extra tags"
  type        = map(string)
  default     = {}
}

variable "web" {
  description = "Web tier settings"
  type = object({
    port           = number
    instance_count = optional(number, 1)
    enable_https   = optional(bool, false)
  })
}

variable "db_password" {
  description = "Database admin password"
  type        = string
  sensitive   = true
  nullable    = false
}
```

| Argument | Technical explanation |
|---|---|
| `variable "env"` | Declares an **input** of the module. Callers set it. Inside the module it is read-only (`var.env`). |
| `type` | The type constraint. Terraform rejects or converts mismatching values. **Always declare it.** An omitted type means `any`, which hides mistakes. |
| `description` | Documentation. It is the module's public contract. |
| `default` | Makes the variable **optional**. With no default, the variable is required, and Terraform prompts or fails. |
| `validation { condition, error_message }` | A custom rule checked at plan time. `condition` must be `true` to pass. From Terraform 1.9 it may refer to other variables. |
| `list(string)` / `map(string)` | Collection types with an element type. |
| `object({...})` | A typed record with named attributes. |
| `optional(type, default)` | An attribute that may be omitted, with a default (Terraform 1.3+). It is only valid **inside `object`**. |
| `sensitive = true` | Redacts the value in plan and apply output and in logs. It is **still in state**. |
| `nullable = false` | Passing `null` is rejected, and the default applies instead. By default variables are nullable. |

### 5.2 Setting variable values and their precedence

```hcl
# terraform.tfvars  (auto-loaded)  or  prod.tfvars  (use with -var-file)
env           = "prod"
instance_type = "m6i.large"
allowed_cidrs = ["203.0.113.0/24"]

web = {
  port           = 8080
  instance_count = 3
}
```

```bash
terraform apply -var-file=prod.tfvars -var="instance_type=m6i.xlarge"
export TF_VAR_db_password='s3cr3t'      # keeps secrets out of files and shell history
```

Order of precedence, **lowest to highest** (the later one wins):

1. `default` in the variable block
2. Environment variables `TF_VAR_name`
3. `terraform.tfvars`
4. `terraform.tfvars.json`
5. `*.auto.tfvars` and `*.auto.tfvars.json` (alphabetical)
6. `-var` and `-var-file` on the command line (in the order given)

### 5.3 `locals.tf`: derived values

```hcl
locals {
  name_prefix = "acme-${var.env}"
  is_prod     = var.env == "prod"

  common_tags = merge(
    var.tags,
    {
      Environment = var.env
      Owner       = "platform-team"
    }
  )

  web_ingress_cidrs = length(var.allowed_cidrs) > 0 ? var.allowed_cidrs : ["10.0.0.0/8"]
}
```

| Concept | Technical explanation |
|---|---|
| `locals { }` | Named expressions evaluated within the module. They are **not inputs**, so callers cannot override them. |
| Why use them | Remove repetition (DRY), give a name to a complex expression, and compute a value once. |
| `merge(a, b)` | Combines maps. On key conflicts the **last argument wins**. |
| `cond ? a : b` | Conditional expression. Both branches must produce compatible types. |
| Use sparingly | Too many locals force readers to hop around. Use a local only when it removes duplication or clarifies. |

### 5.4 Updated `main.tf` using the inputs

```hcl
resource "aws_security_group" "web" {
  name_prefix = "${local.name_prefix}-web-"
  description = "Web tier"
  vpc_id      = data.aws_vpc.default.id

  ingress {
    description = "App port"
    from_port   = var.web.port
    to_port     = var.web.port
    protocol    = "tcp"
    cidr_blocks = local.web_ingress_cidrs
  }

  tags = local.common_tags

  lifecycle {
    create_before_destroy = true
  }
}
```

| Argument | Technical explanation |
|---|---|
| `name_prefix` | AWS appends a unique suffix. Needed with `create_before_destroy` because two security groups cannot share a name at the same time. |
| `var.web.port` | Attribute access on an `object` variable. |
| `lifecycle.create_before_destroy` | On replacement, create the new object **before** deleting the old one, so dependents are never left without it. |

### 5.5 Outputs with more detail

```hcl
output "web_security_group_id" {
  description = "Security group of the web tier"
  value       = aws_security_group.web.id
}

output "db_endpoint" {
  description = "Database endpoint (marked sensitive)"
  value       = "db.internal:5432"
  sensitive   = true
}
```

### 5.6 Data sources: the important points

| Point | Detail |
|---|---|
| Purpose | Read data that Terraform does **not** manage: AMIs, the current account, existing VPCs, other teams' resources. |
| When read | Normally during **plan**. If its arguments depend on something not yet created, it is deferred to apply, and the dependent values become `(known after apply)`. |
| Useful ones | `aws_caller_identity`, `aws_region`, `aws_availability_zones`, `aws_iam_policy_document`, `aws_ssm_parameter`, `aws_ami` |
| Risk | A lookup that returns several results (for example an AMI filter without `most_recent`) fails, or changes silently. Make filters specific. |

```hcl
data "aws_caller_identity" "current" {}

data "aws_availability_zones" "available" {
  state = "available"
}

# Build IAM policy JSON safely with HCL instead of hand-written JSON strings
data "aws_iam_policy_document" "read_logs" {
  statement {
    sid       = "ReadLogs"
    effect    = "Allow"
    actions   = ["s3:GetObject", "s3:ListBucket"]
    resources = [aws_s3_bucket.logs.arn, "${aws_s3_bucket.logs.arn}/*"]
  }
}
```

| Part | Technical explanation |
|---|---|
| `aws_caller_identity` | Returns the account ID, ARN and user ID of the credentials in use. It has no arguments, hence the empty `{}`. |
| `aws_availability_zones` | Lists the AZs for the region. The `state` filter excludes unavailable ones. |
| `aws_iam_policy_document` | Generates a policy **JSON** document (`.json` attribute) from typed blocks. It is the recommended way to write policies, because it validates structure and avoids escaping bugs. |

---

## 6. Level 3 – Meta-arguments and expressions

**Meta-arguments** work on any resource (and some on modules and data sources): `count`, `for_each`, `depends_on`, `lifecycle`, `provider`.

### 6.1 `count`: N identical copies

```hcl
resource "aws_instance" "web" {
  count         = var.web.instance_count
  ami           = data.aws_ami.al2023.id
  instance_type = var.instance_type

  tags = {
    Name = "${local.name_prefix}-web-${count.index}"
  }
}

# Conditional resource: 0 or 1
resource "aws_eip" "web" {
  count    = local.is_prod ? 1 : 0
  instance = aws_instance.web[0].id
  domain   = "vpc"
}
```

| Concept | Technical explanation |
|---|---|
| `count = N` | Creates N instances, addressed `aws_instance.web[0]`, `[1]`, ... |
| `count.index` | Zero-based index of the current copy. |
| `count = cond ? 1 : 0` | The standard way to create something **optionally**. Reference it later with `one(aws_eip.web[*].id)` or `length(...)` guards. |
| **Weakness** | Instances are tracked by **position**. Removing item 0 from a list shifts all the others, and Terraform plans to **destroy and re-create** items that did not change. Use `count` only for "N identical things" or on/off switches. |

### 6.2 `for_each`: one per key (preferred)

```hcl
variable "buckets" {
  type = map(object({
    versioning  = optional(bool, true)
    expire_days = optional(number)
  }))
  default = {
    logs    = { expire_days = 90 }
    uploads = {}
  }
}

resource "aws_s3_bucket" "this" {
  for_each = var.buckets
  bucket   = "acme-${var.env}-${each.key}"
}

resource "aws_s3_bucket_versioning" "this" {
  for_each = { for k, v in var.buckets : k => v if v.versioning }

  bucket = aws_s3_bucket.this[each.key].id

  versioning_configuration {
    status = "Enabled"
  }
}
```

| Concept | Technical explanation |
|---|---|
| `for_each = map or set(string)` | One instance per element, addressed by **key**: `aws_s3_bucket.this["logs"]`. |
| `each.key` / `each.value` | The key and value of the current element. For a set, key and value are the same string. |
| **Why better than count** | Adding or removing one key affects only that instance. There is no index shifting. |
| Converting a list | `for_each = toset(var.names)` for plain strings. For a list of objects, build a map: `{ for o in var.items : o.name => o }`. |
| **Rule** | The `for_each` **keys must be known at plan time**. Values may be unknown. Keys derived from `aws_xxx.id` cause the error `The "for_each" map includes keys derived from resource attributes that cannot be determined until apply`. Use static names for keys. |
| `{ for k, v in map : k => v if cond }` | A **for expression** that filters a map, so a resource can be created only for some keys. |
| `aws_s3_bucket_versioning` | Since AWS provider v4 many S3 settings are **separate resources**. The older inline `versioning {}` block is deprecated. |

Choosing between them:

| Situation | Use |
|---|---|
| Resource on or off | `count = var.enabled ? 1 : 0` |
| N identical copies, nothing distinguishes them | `count` |
| Items with identities (names, AZs, users) | `for_each` |
| Items might be added or removed from the middle | `for_each` |

### 6.3 `depends_on`

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"

  depends_on = [aws_iam_role_policy_attachment.app] # hidden dependency
}
```

| Point | Detail |
|---|---|
| Purpose | Forces an ordering that the reference graph cannot see. |
| When | Side-effect dependencies (an IAM policy needed at boot, a firewall rule needed before a connection test). |
| Cost | A resource that has `depends_on` on a module or data source may defer its reads to apply, which makes more values unknown. Use it as a last resort. |

### 6.4 `lifecycle`

```hcl
resource "aws_db_instance" "main" {
  # ...

  lifecycle {
    prevent_destroy       = true
    create_before_destroy = true
    ignore_changes        = [password, tags["LastScan"]]
    replace_triggered_by  = [aws_security_group.db.id]

    precondition {
      condition     = var.env != "prod" || var.multi_az
      error_message = "Production databases must be multi-AZ."
    }

    postcondition {
      condition     = self.storage_encrypted
      error_message = "Database storage must be encrypted."
    }
  }
}
```

| Setting | Technical explanation |
|---|---|
| `prevent_destroy` | Any plan that would destroy this object **fails**. This protects databases and state buckets. It does not stop someone from removing the block (and the resource with it). |
| `create_before_destroy` | Reverses the replacement order. Needed when a unique-named dependent must stay available. It propagates to the dependencies of the resource. |
| `ignore_changes` | Terraform ignores differences in the listed arguments. Used for values that something else manages (autoscaling `desired_capacity`, tags set by a scanner, passwords rotated outside Terraform). `ignore_changes = all` is a code smell. |
| `replace_triggered_by` | Replaces this resource whenever the referenced object changes (Terraform 1.2+). |
| `precondition` | A check **before** the resource is changed. It validates assumptions about inputs and data. |
| `postcondition` | A check **after** the resource exists. It validates the result (`self` is the resource). |

### 6.5 `provider` alias (multi-region and multi-account)

```hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "dr"
  region = "ap-southeast-1"
}

resource "aws_s3_bucket" "replica" {
  provider = aws.dr
  bucket   = "acme-${var.env}-replica"
}
```

| Concept | Technical explanation |
|---|---|
| Default provider | The block without `alias`. Resources use it unless told otherwise. |
| `alias` | Creates an additional configuration of the same provider with a different region, account or role. |
| `provider = aws.dr` | Selects the configuration for one resource. For a module, use `providers = { aws = aws.dr }`. |

### 6.6 `for` expressions, splat and conditionals

```hcl
locals {
  names = ["web", "api", "worker"]

  upper_names = [for n in local.names : upper(n)]               # list -> list
  name_index  = { for i, n in local.names : n => i }            # list -> map
  big         = [for n in local.names : n if length(n) > 3]     # filter
  by_tier     = { for s in var.services : s.tier => s.name... } # group with "..." (var.services = list of objects with tier and name)
}

output "instance_ids" {
  value = aws_instance.web[*].id # splat (works with count)
}

output "bucket_arns" {
  value = [for b in aws_s3_bucket.this : b.arn] # for_each resources are maps, so use for
}
```

| Syntax | Technical explanation |
|---|---|
| `[for x in coll : expr]` | Produces a **tuple/list**. |
| `{ for k, v in coll : key => value }` | Produces an **object/map**. Duplicate keys are an error unless you use the grouping mode `...`. |
| `if cond` | Filters elements. |
| `key => value...` | Grouping mode. Each key gets a **list** of values. |
| `aws_instance.web[*].id` | **Splat**. Shorthand for `[for i in aws_instance.web : i.id]`. It works on lists (`count`), not on `for_each` maps. For maps use `values(...)` or a `for` expression. |

### 6.7 `dynamic` blocks

Generate repeated **nested blocks** from data, instead of copy-pasting.

```hcl
variable "ingress_rules" {
  type = list(object({
    port        = number
    cidr_blocks = list(string)
    description = optional(string, "managed by terraform")
  }))
}

resource "aws_security_group" "app" {
  name_prefix = "${local.name_prefix}-app-"
  vpc_id      = data.aws_vpc.default.id

  dynamic "ingress" {
    for_each = var.ingress_rules

    content {
      description = ingress.value.description
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ingress.value.cidr_blocks
    }
  }
}
```

| Part | Technical explanation |
|---|---|
| `dynamic "ingress"` | The label names the nested block type to generate. It must be a block the resource accepts. |
| `for_each` | The collection to iterate. |
| `content { }` | The body of each generated block. |
| `ingress.value` / `ingress.key` | The iterator, **named after the block label** (change it with `iterator = x`). |
| Overuse | Dynamic blocks hurt readability. Use them only when the number of blocks really varies. |

### 6.8 `templatefile`, `jsonencode` and `terraform_data`

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.al2023.id
  instance_type = var.instance_type

  user_data = templatefile("${path.module}/templates/user_data.sh.tftpl", {
    env      = var.env
    packages = ["nginx", "jq"]
  })

  user_data_replace_on_change = true
}
```

`templates/user_data.sh.tftpl`:

```bash
#!/bin/bash
echo "ENV=${env}" > /etc/app.env
%{ for p in packages ~}
dnf install -y ${p}
%{ endfor ~}
```

| Part | Technical explanation |
|---|---|
| `templatefile(path, vars)` | Renders a file with `${...}` interpolation and `%{ if }` / `%{ for }` directives. Only the variables you pass are available inside. |
| `path.module` | The directory of the current module. Always build file paths from it, not from relative strings. |
| `~` in `%{ for p in packages ~}` | Strips the whitespace and newline so the output has no blank lines. |
| `user_data_replace_on_change` | Replaces the instance when the script changes. Otherwise EC2 would only update it on the next stop and start. |
| `jsonencode({...})` | Converts an HCL object to a JSON string, which is the safest way to produce IAM or ECS JSON. |
| `terraform_data` (1.4+) | A built-in resource without a provider. It replaces the old `null_resource` for triggers and holding values. |

---

## 7. Level 4 – State, backends and refactoring

### 7.1 What state is

State (`terraform.tfstate`) is a JSON document that maps **resource addresses** to **real IDs and all attributes**.

| Fact | Consequence |
|---|---|
| Without state, Terraform cannot know which real objects it owns | Losing state means Terraform would try to create everything again. |
| It contains **every attribute in plain text**, including passwords and keys | Encrypt it, restrict access, never commit it to Git. |
| It is a cache of reality plus metadata (dependencies, provider) | You can refresh it, but not rebuild it without import. |
| One writer at a time | **Locking** prevents two applies from corrupting it. |

### 7.2 Remote backend (S3 with locking)

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tfstate-prod"
    key          = "network/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true # S3-native locking (Terraform 1.10+)
    # dynamodb_table = "acme-tf-locks"   # older approach, deprecated in newer versions
  }
}
```

| Argument | Technical explanation |
|---|---|
| `backend "s3"` | Where state is stored and locked. Local state is fine for learning, never for a team. |
| `bucket` | A dedicated, **versioned**, private, encrypted bucket. Versioning lets you recover from a bad state write. |
| `key` | The object path of this stack's state. Use one unique key per stack and environment: `<env>/<stack>/terraform.tfstate`. |
| `encrypt` | Server-side encryption of the state object. Add a KMS key if required. |
| `use_lockfile` | Locks by writing a `.tflock` object next to the state (conditional write). It removes the need for DynamoDB. For older Terraform use `dynamodb_table` with a table that has a `LockID` string key. |
| Restriction | A backend block **cannot use variables or locals**, because it is read before anything else is evaluated. Pass values with `-backend-config`, or use partial configuration. |

```bash
terraform init \
  -backend-config="bucket=acme-tfstate-prod" \
  -backend-config="key=network/terraform.tfstate" \
  -backend-config="region=ap-south-1"

terraform init -migrate-state      # move existing local state into the new backend
```

### 7.3 Bootstrapping the state bucket

You cannot store state in a bucket that Terraform has not yet created. The usual pattern:

1. A small **bootstrap** stack with **local** state creates the bucket (versioning, encryption, public access block, bucket policy).
2. Switch the bootstrap stack to the remote backend with `init -migrate-state`, or keep that one small state safe in version control (without secrets) or in a separate account.
3. All other stacks use the bucket as their backend.

```hcl
resource "aws_s3_bucket" "state" {
  bucket = "acme-tfstate-prod"

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket                  = aws_s3_bucket.state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### 7.4 Workspaces versus separate directories

| | Workspaces (`terraform workspace new dev`) | Separate directories or state keys per environment |
|---|---|---|
| State | Same backend config, a different state per workspace | Completely separate |
| Code | Identical across environments | Can differ per environment |
| Risk | Easy to apply in the **wrong workspace** by mistake. Hard to see which one is active. | Explicit, visible in the path |
| Access control | Hard to give prod different permissions | Different backends, accounts and roles per environment |
| Typical use | Short-lived copies (feature branches, tests) | **Long-lived environments such as dev, staging and prod** |

Note: Terraform workspaces are not the same as HCP Terraform workspaces.

### 7.5 State commands

```bash
terraform state list                              # all addresses
terraform state show aws_instance.web             # attributes of one resource
terraform state mv aws_instance.web aws_instance.app   # rename without destroying
terraform state rm aws_instance.legacy            # forget (does NOT delete the real object)
terraform state pull > backup.tfstate             # download for inspection
terraform force-unlock <LOCK_ID>                  # only if you are sure no run is active
terraform apply -refresh-only                     # accept real-world values into state
```

Prefer the **declarative** refactoring blocks below over manual `state mv` and `state rm`. They are reviewable in a pull request.

### 7.6 `moved`, `import` and `removed`

```hcl
# Rename or restructure without destroy/create
moved {
  from = aws_instance.web
  to   = aws_instance.app
}

moved {
  from = aws_instance.app
  to   = aws_instance.app["primary"] # count/for_each migration
}

# Bring an existing resource under management (Terraform 1.5+)
import {
  to = aws_s3_bucket.legacy
  id = "acme-legacy-bucket"
}

# Stop managing a resource without destroying it (Terraform 1.7+)
removed {
  from = aws_instance.old

  lifecycle {
    destroy = false
  }
}
```

| Block | Technical explanation |
|---|---|
| `moved` | Tells Terraform that an object changed **address**, not identity. The plan shows `has moved to`. Keep it in the code until every environment has applied it. |
| `import` | Adds an existing object to state at apply, and fits the normal plan/review flow. `terraform plan -generate-config-out=generated.tf` can draft the HCL for you. You must still review and clean it. |
| `removed` with `destroy = false` | Removes the object from state but keeps the real resource. Replaces `state rm` with something visible in code review. |

### 7.7 Drift

| Cause | Handling |
|---|---|
| Someone changed a resource in the console | `terraform plan` shows it as a diff. Apply to **revert**, or update the code to **accept** it. |
| A value is managed elsewhere (autoscaling, scanner) | Add it to `ignore_changes`. |
| You want to record reality without changing the code | `terraform apply -refresh-only` |
| Prevent it | Restrict console write access, run scheduled `plan` jobs that alert on a non-empty diff. |

### 7.8 Sharing data between stacks

```hcl
# Option A: read another stack's outputs from its state (couples you to its state access)
data "terraform_remote_state" "network" {
  backend = "s3"

  config = {
    bucket = "acme-tfstate-prod"
    key    = "network/terraform.tfstate"
    region = "ap-south-1"
  }
}

locals {
  vpc_id = data.terraform_remote_state.network.outputs.vpc_id
}

# Option B (often cleaner): publish to SSM Parameter Store and read it back
resource "aws_ssm_parameter" "vpc_id" {
  name  = "/acme/${var.env}/network/vpc_id"
  type  = "String"
  value = aws_vpc.this.id
}

data "aws_ssm_parameter" "vpc_id" {
  name = "/acme/${var.env}/network/vpc_id"
}
```

| Option | Trade-off |
|---|---|
| `terraform_remote_state` | Simple, but the reader needs read access to the **entire** state, which holds all secrets. Only outputs are exposed to the code, but the file is readable. |
| SSM, or any data source lookup | Looser coupling. The reader sees only what you published. Not tied to Terraform. |

---

## 8. Level 5 – Modules

A **module** is a directory of `.tf` files with a defined interface (variables in, outputs out). Every Terraform configuration is a module. The one you run `terraform` in is the **root module**, and the ones it calls are **child modules**.

### 8.1 Why modules

| Reason | Detail |
|---|---|
| Reuse | One tested VPC definition for every environment |
| Encapsulation | Callers see a small interface, not 40 resources |
| Standards | Security defaults (encryption, tags) are built in once |
| Testing and versioning | A module can be tested and released independently |

### 8.2 Standard module layout

```
modules/vpc/
├── main.tf          # resources
├── variables.tf     # inputs
├── outputs.tf       # outputs
├── versions.tf      # required_providers (no provider configuration!)
├── README.md        # usage, generated by terraform-docs
└── tests/
    └── vpc.tftest.hcl
```

### 8.3 A complete child module: `modules/vpc`

`variables.tf`

```hcl
variable "name" {
  description = "Name prefix for all resources"
  type        = string
}

variable "cidr_block" {
  description = "VPC CIDR, for example 10.0.0.0/16"
  type        = string

  validation {
    condition     = can(cidrhost(var.cidr_block, 0))
    error_message = "cidr_block must be a valid CIDR."
  }
}

variable "az_count" {
  description = "Number of AZs to use (1-3)"
  type        = number
  default     = 2

  validation {
    condition     = var.az_count >= 1 && var.az_count <= 3
    error_message = "az_count must be between 1 and 3."
  }
}

variable "enable_nat_gateway" {
  description = "Create NAT gateways so private subnets can reach the internet"
  type        = bool
  default     = false
}

variable "single_nat_gateway" {
  description = "Use one shared NAT gateway (cheaper) instead of one per AZ"
  type        = bool
  default     = true
}

variable "tags" {
  description = "Tags applied to all resources"
  type        = map(string)
  default     = {}
}
```

`main.tf`

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs             = slice(data.aws_availability_zones.available.names, 0, var.az_count)
  public_subnets  = { for i, az in local.azs : az => cidrsubnet(var.cidr_block, 8, i) }
  private_subnets = { for i, az in local.azs : az => cidrsubnet(var.cidr_block, 8, i + 100) }
  nat_azs         = var.enable_nat_gateway ? (var.single_nat_gateway ? [local.azs[0]] : local.azs) : []
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr_block
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(var.tags, { Name = var.name })
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = merge(var.tags, { Name = var.name })
}

resource "aws_subnet" "public" {
  for_each = local.public_subnets

  vpc_id                  = aws_vpc.this.id
  availability_zone       = each.key
  cidr_block              = each.value
  map_public_ip_on_launch = true

  tags = merge(var.tags, { Name = "${var.name}-public-${each.key}", Tier = "public" })
}

resource "aws_subnet" "private" {
  for_each = local.private_subnets

  vpc_id            = aws_vpc.this.id
  availability_zone = each.key
  cidr_block        = each.value

  tags = merge(var.tags, { Name = "${var.name}-private-${each.key}", Tier = "private" })
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  tags   = merge(var.tags, { Name = "${var.name}-public" })
}

resource "aws_route" "public_internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.this.id
}

resource "aws_route_table_association" "public" {
  for_each = aws_subnet.public

  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

resource "aws_eip" "nat" {
  for_each = toset(local.nat_azs)

  domain = "vpc"
  tags   = merge(var.tags, { Name = "${var.name}-nat-${each.key}" })
}

resource "aws_nat_gateway" "this" {
  for_each = toset(local.nat_azs)

  allocation_id = aws_eip.nat[each.key].id
  subnet_id     = aws_subnet.public[each.key].id
  tags          = merge(var.tags, { Name = "${var.name}-${each.key}" })

  depends_on = [aws_internet_gateway.this]
}

resource "aws_route_table" "private" {
  for_each = local.private_subnets

  vpc_id = aws_vpc.this.id
  tags   = merge(var.tags, { Name = "${var.name}-private-${each.key}" })
}

resource "aws_route" "private_nat" {
  for_each = var.enable_nat_gateway ? local.private_subnets : {}

  route_table_id         = aws_route_table.private[each.key].id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.this[var.single_nat_gateway ? local.azs[0] : each.key].id
}

resource "aws_route_table_association" "private" {
  for_each = aws_subnet.private

  subnet_id      = each.value.id
  route_table_id = aws_route_table.private[each.key].id
}
```

`outputs.tf`

```hcl
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.this.id
}

output "public_subnet_ids" {
  description = "Public subnet IDs, ordered by AZ"
  value       = [for az in local.azs : aws_subnet.public[az].id]
}

output "private_subnet_ids" {
  description = "Private subnet IDs, ordered by AZ"
  value       = [for az in local.azs : aws_subnet.private[az].id]
}
```

`versions.tf`

```hcl
terraform {
  required_version = ">= 1.9.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0"
    }
  }
}
```

| Part | Technical explanation |
|---|---|
| `slice(list, 0, n)` | Takes the first `n` AZ names. The AZ list comes from a data source with no unknown inputs, so the keys are **known at plan** and safe for `for_each`. |
| `cidrsubnet(prefix, newbits, netnum)` | Carves a subnet out of a CIDR. `cidrsubnet("10.0.0.0/16", 8, 1)` is `10.0.1.0/24`. Public uses `i`, private uses `i + 100`, so they never overlap. |
| `{ for i, az in local.azs : az => ... }` | Turns a list into a **map keyed by AZ**. The key is stable, so subnets are identified by AZ, not by position. |
| `aws_subnet.public` with `for_each` | A map of resource objects. `aws_subnet.public["ap-south-1a"].id` addresses one. |
| `for_each = aws_subnet.public` in the association | **Chained for_each**: iterate over another resource's map. The keys are inherited and known, so there is no "unknown key" problem. |
| `toset(local.nat_azs)` | `for_each` accepts a set of strings. An empty list means zero NAT gateways. |
| `var.enable_nat_gateway ? local.private_subnets : {}` | The conditional-`for_each` idiom for an on/off resource that still has keys. |
| `aws_nat_gateway.this[... ? local.azs[0] : each.key]` | Chooses which gateway a private route uses: always the first when shared, or the one in the same AZ. |
| `depends_on = [aws_internet_gateway.this]` | The NAT gateway needs the IGW to be attached first. This dependency is hidden, so it is declared explicitly. |
| `merge(var.tags, { Name = ... })` | Caller-supplied tags plus a computed `Name`. |
| `output ... [for az in local.azs : ...]` | Returns IDs in a **deterministic order**. Iterating a map directly would sort alphabetically by key. |
| `versions.tf` with `>= 5.0` | A module declares **minimum** requirements and no `provider` block. The root module chooses the region and credentials. |

### 8.4 Calling the module from a root module

```hcl
module "vpc" {
  source = "../../modules/vpc"

  name               = "acme-${var.env}"
  cidr_block         = var.vpc_cidr
  az_count           = 3
  enable_nat_gateway = true
  single_nat_gateway = var.env != "prod"

  tags = local.common_tags
}

module "web" {
  source = "../../modules/web"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnet_ids
}
```

| Part | Technical explanation |
|---|---|
| `module "vpc"` | The label is the module's **instance name**. Its address is `module.vpc`. |
| `source` | Where the code lives: a relative path, a Git URL, a registry address or an S3 or GCS archive. |
| Arguments | Set the child's input variables. A required child variable must be set here. |
| `module.vpc.vpc_id` | Reads a child **output**. A parent can only see outputs, never the child's internal resources. |
| `single_nat_gateway = var.env != "prod"` | Cost control. One NAT outside prod, one per AZ in prod for resilience. |
| Dependency | Passing `module.vpc.vpc_id` into `module.web` makes `web` wait for `vpc` automatically. |

### 8.5 Module sources and versioning

```hcl
# Public registry module, pinned to a version range
module "vpc_registry" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
}

# Git source, pinned to a tag (immutable) -- a branch would move under you
module "vpc_git" {
  source = "git::https://github.com/acme/terraform-modules.git//vpc?ref=v1.4.0"
}
```

| Rule | Why |
|---|---|
| Always pin a `version` or `ref` | An unpinned module changes without a code change in your repo. |
| `//subdir` in a Git source | Selects a folder inside the repository. |
| Private registry or Git tags for **shared** modules | Gives consumers explicit upgrades through pull requests. |
| Local paths are fine inside one repository | Versioned together with the caller. |
| Re-run `terraform init` after changing a source or version | Modules are downloaded into `.terraform/modules`. |

### 8.6 Scaling a module with `for_each`

```hcl
module "bucket" {
  source   = "../../modules/s3-bucket"
  for_each = var.buckets

  name       = "acme-${var.env}-${each.key}"
  versioning = each.value.versioning
}

output "bucket_arns" {
  value = { for k, m in module.bucket : k => m.arn }
}
```

Modules support `count`, `for_each`, `depends_on` and `providers` (since Terraform 0.13).

### 8.7 Passing provider configuration

```hcl
# Child module: declare that it expects an extra provider configuration
terraform {
  required_providers {
    aws = {
      source                = "hashicorp/aws"
      version               = ">= 5.0"
      configuration_aliases = [aws.replica]
    }
  }
}
```

```hcl
# Root module: pass it explicitly
module "bucket" {
  source = "../../modules/replicated-bucket"

  providers = {
    aws         = aws
    aws.replica = aws.dr
  }
}
```

A module that contains its own `provider` block cannot use `count`, `for_each` or `depends_on`, and cannot be removed cleanly. **Do not put provider blocks in reusable modules.**

### 8.8 Module design rules

| Do | Don't |
|---|---|
| Keep an interface small: few, well-typed variables with descriptions | Expose every resource argument as a variable (a thin wrapper adds no value) |
| Provide safe defaults (encryption on, public access off) | Default to insecure values |
| Output IDs and ARNs that callers need | Make callers reach into module internals |
| Compose small modules from the root | Build deep module trees (module calling module calling module) |
| Validate inputs with `validation` blocks | Let a bad value fail 10 minutes later in the cloud API |
| Document with `terraform-docs`, version with tags | Change the interface without a major version bump |
| Use `moved` blocks when you refactor resource names | Rename resources and surprise users with destroy and create |

### 8.9 Testing a module (`terraform test`)

`modules/vpc/tests/vpc.tftest.hcl`

```hcl
mock_provider "aws" {
  mock_data "aws_availability_zones" {
    defaults = {
      names = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
    }
  }
}

run "creates_one_public_subnet_per_az" {
  command = plan

  variables {
    name       = "test"
    cidr_block = "10.0.0.0/16"
    az_count   = 2
  }

  assert {
    condition     = length(aws_subnet.public) == 2
    error_message = "Expected two public subnets."
  }

  assert {
    condition     = length(aws_nat_gateway.this) == 0
    error_message = "NAT gateways must be off by default."
  }
}

run "rejects_invalid_cidr" {
  command = plan

  variables {
    name       = "test"
    cidr_block = "not-a-cidr"
  }

  expect_failures = [var.cidr_block]
}
```

| Part | Technical explanation |
|---|---|
| `*.tftest.hcl` | Test files discovered by `terraform test` (Terraform 1.6+). |
| `mock_provider` (1.7+) | Fakes the provider, so tests run offline with no credentials and no cost. |
| `mock_data ... defaults` | Supplies the values a data source would return. |
| `run` | One test step. `command = plan` checks planned values. `command = apply` creates **real** resources and destroys them afterwards. |
| `variables` | Input values for this run. |
| `assert` | A condition that must be true. It can reference resources, outputs and variables of the module under test. |
| `expect_failures` | The run **passes** only if the listed object (here a variable validation) fails. It tests your guard rails. |

---

## 9. Level 6 – Advanced techniques

### 9.1 Multi-account and assume-role

```hcl
variable "account_ids" {
  type = map(string)
  default = {
    dev  = "111111111111"
    prod = "222222222222"
  }
}

provider "aws" {
  region = "ap-south-1"

  assume_role {
    role_arn     = "arn:aws:iam::${var.account_ids[var.env]}:role/terraform-deploy"
    session_name = "terraform-${var.env}"
  }

  allowed_account_ids = [var.account_ids[var.env]]
}
```

| Argument | Technical explanation |
|---|---|
| `assume_role` | The provider calls STS to get temporary credentials for the target account. CI needs only one identity that can assume the per-environment roles. |
| `allowed_account_ids` | A **safety net**. Terraform refuses to run if the credentials belong to another account, which prevents a dev apply from hitting prod. |
| Variables in `provider` | Allowed. The restriction on variables applies only to the `backend` block. |

### 9.2 Nested loops with `flatten`

`for_each` needs a **flat map**. To create resources for a collection inside a collection, flatten first.

```hcl
variable "teams" {
  type = map(object({
    members = list(string)
  }))
  default = {
    platform = { members = ["asha", "ravi"] }
    data     = { members = ["meena"] }
  }
}

locals {
  memberships = flatten([
    for team, cfg in var.teams : [
      for member in cfg.members : {
        key    = "${team}/${member}"
        team   = team
        member = member
      }
    ]
  ])

  membership_map = { for m in local.memberships : m.key => m }
}

resource "aws_iam_user" "member" {
  for_each = local.membership_map
  name     = each.value.member
  tags     = { Team = each.value.team }
}
```

| Part | Technical explanation |
|---|---|
| Inner `for` | Produces a list of objects per team, which gives a list of lists. |
| `flatten` | Collapses nested lists into one list. |
| `key = "${team}/${member}"` | A **unique, stable key**. It is the identity of the resource in state. |
| `{ for m in ... : m.key => m }` | The final map for `for_each`. |
| Alternative | `setproduct(a, b)` builds the cross-product of two lists. |

### 9.3 `check` blocks and continuous validation

```hcl
check "app_is_healthy" {
  data "http" "health" {
    url = "https://${aws_lb.app.dns_name}/health"
  }

  assert {
    condition     = data.http.health.status_code == 200
    error_message = "Application health endpoint did not return 200."
  }
}
```

| Part | Technical explanation |
|---|---|
| `check` (1.5+) | A validation that runs at the **end of plan and apply**. A failure produces a **warning**, not an error, so it does not block the run. |
| Scoped `data` | A data source declared inside the check. If it fails, only a warning appears and the rest of the run is unaffected. |
| Compare with `precondition` | Preconditions and postconditions **block** a resource. `check` only reports, which suits monitoring-style assertions. |

### 9.4 Secrets

| Approach | Verdict |
|---|---|
| Hard-coded in `.tf` or `.tfvars` | **Never.** It ends up in Git. |
| `TF_VAR_...` from a secret store in CI | Acceptable for inputs, but the value **still lands in state**. |
| Provider-generated secrets (`random_password`, `manage_master_user_password = true` on RDS) | Better: nobody types the secret, though it is still in state for `random_password`. |
| Read from a secret manager with a data source | Pulls a value that is stored in state. |
| **Ephemeral resources and write-only arguments** (Terraform 1.10 and 1.11+) | Best where the provider supports it: the value is **not persisted in state or plan**. |

```hcl
resource "aws_db_instance" "main" {
  identifier                  = "${local.name_prefix}-db"
  engine                      = "postgres"
  instance_class              = "db.t4g.medium"
  allocated_storage           = 50
  username                    = "app_admin"
  manage_master_user_password = true # RDS stores the password in Secrets Manager
  storage_encrypted           = true
  skip_final_snapshot         = false
  final_snapshot_identifier   = "${local.name_prefix}-db-final"
}
```

Whatever you choose: **encrypt state, restrict who can read it, and treat state as a secret.**

### 9.5 Provisioners and `terraform_data`

| Tool | Use |
|---|---|
| `provisioner "local-exec"` / `"remote-exec"` | A **last resort**. They are not declarative, they are not idempotent, and a failure leaves a tainted resource. Prefer `user_data`, cloud-init, configuration management or a proper provider resource. |
| `terraform_data` with `triggers_replace` | Re-run an action when an input changes. |

```hcl
resource "terraform_data" "db_migration" {
  triggers_replace = [var.app_version]

  provisioner "local-exec" {
    command = "./scripts/migrate.sh ${var.app_version}"
  }
}
```

### 9.6 Forcing recreation

```bash
terraform apply -replace="aws_instance.web[0]"     # replaces taint
terraform plan  -target=module.vpc                 # exceptional use only
```

`-replace` is the current way to recreate a resource. The old `terraform taint` command is deprecated.

### 9.7 Ordering and zero-downtime replacement

| Technique | Where |
|---|---|
| `create_before_destroy` | Security groups, launch templates, certificates |
| `name_prefix` instead of a fixed `name` | Needed so that old and new objects can coexist |
| `replace_triggered_by` | Rotate an instance when a launch template version changes |
| Blue/green with a weighted target group | Two stacks or two module instances, shift the weights |

### 9.8 Performance and scale

| Problem | Solution |
|---|---|
| Slow plans on a huge state | Split into smaller stacks |
| API rate limits | `-parallelism=5`, or fewer resources per stack |
| Slow refresh | `-refresh=false` for quick local iteration (never in CI) |
| Large `for_each` over a data source | Keep keys static to avoid unknown values |
| Many similar stacks | Generate with Terragrunt, Terraform Stacks or your own pipeline templates |

---

## 10. Project layout for multiple environments

### 10.1 Recommended: shared modules, one root per environment and stack

```
infra/
├── modules/                      # reusable, versioned building blocks
│   ├── vpc/
│   ├── web/
│   └── s3-bucket/
├── live/                         # what actually gets deployed
│   ├── dev/
│   │   ├── network/
│   │   │   ├── main.tf           # calls ../../../modules/vpc
│   │   │   ├── backend.tf
│   │   │   ├── variables.tf
│   │   │   └── dev.auto.tfvars
│   │   └── app/
│   └── prod/
│       ├── network/
│       └── app/
├── .github/workflows/terraform.yml
├── .pre-commit-config.yaml
└── .gitignore
```

| Point | Reason |
|---|---|
| One directory = one state | Clear blast radius, easy to give per-environment IAM permissions |
| Environments call the **same modules** | Promote a change by bumping the module ref or version in dev first |
| `*.auto.tfvars` per directory | Environment-specific values load automatically, with no `-var-file` mistakes |
| Duplicate `backend.tf` per root | Small repetition is acceptable. DRY tools such as Terragrunt reduce it if it hurts. |

### 10.2 `.gitignore` for Terraform

```
.terraform/
*.tfstate
*.tfstate.*
crash.log
*.tfplan
tfplan
override.tf
override.tf.json
*_override.tf
```

Add `*.tfvars` to the list only if your tfvars files contain secrets. Non-secret `*.auto.tfvars` files are normally committed. (In `.gitignore`, a comment must be on its own line, not after a pattern.)

Commit `.terraform.lock.hcl`. It is **not** a secret and keeps provider versions consistent.

---

## 11. Quality, security and CI/CD

### 11.1 Local checks and pre-commit

```bash
terraform fmt -check -recursive
terraform validate
tflint --recursive                 # provider-aware linting (invalid instance types, deprecated args)
trivy config .                     # misconfiguration scan (also: checkov, tfsec)
terraform-docs markdown table modules/vpc > modules/vpc/README.md
```

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: <latest-release-tag>   # pin an explicit tag in your repo
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
      - id: terraform_docs
```

| Tool | What it catches |
|---|---|
| `fmt` | Style and indentation, enforced for consistent diffs |
| `validate` | Syntax, wrong argument names, type errors, with no cloud calls |
| `tflint` | Invalid values the provider schema allows but AWS rejects, unused declarations |
| `trivy`, `checkov`, `tfsec` | Public buckets, open security groups, unencrypted storage |
| `terraform test` | Module behavior and input validation |
| Policy as code (OPA/Conftest, Sentinel) | Organization rules evaluated on the **plan JSON** (`terraform show -json tfplan`) |

### 11.2 CI/CD pipeline (GitHub Actions with OIDC)

```yaml
name: terraform
on:
  pull_request:
    paths: ["infra/live/prod/network/**", "infra/modules/**"]
  push:
    branches: [main]

permissions:
  id-token: write          # request an OIDC token, no stored cloud keys
  contents: read
  pull-requests: write

env:
  TF_DIR: infra/live/prod/network

jobs:
  plan:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ${{ env.TF_DIR }}
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.8
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::222222222222:role/terraform-plan
          aws-region: ap-south-1
      - run: terraform fmt -check -recursive
      - run: terraform init -input=false
      - run: terraform validate
      - run: terraform plan -input=false -out=tfplan
      - uses: actions/upload-artifact@v4
        with:
          name: tfplan
          path: ${{ env.TF_DIR }}/tfplan

  apply:
    needs: plan
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production          # requires manual approval in repo settings
    defaults:
      run:
        working-directory: ${{ env.TF_DIR }}
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.8
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::222222222222:role/terraform-apply
          aws-region: ap-south-1
      - uses: actions/download-artifact@v4
        with:
          name: tfplan
          path: ${{ env.TF_DIR }}
      - run: terraform init -input=false
      - run: terraform apply -input=false tfplan
```

| Practice | Why |
|---|---|
| **OIDC federation** instead of long-lived access keys | No secret to leak or rotate. Trust is limited to a repo and branch. |
| **Separate plan and apply roles** | The PR job gets read-only permissions. Only the protected main-branch job can write. |
| Saved plan artifact | Apply runs exactly what was reviewed. An old plan fails if state changed in between, which is the intended safety. |
| `environment: production` with approvers | A human gate before changes to production |
| `-input=false` | Fail instead of hanging on a prompt |
| Plan output posted to the PR | Reviewers read the real diff, not only the code diff |
| Pin the Terraform version | Avoids "works on my machine" and surprise upgrades |
| Concurrency control | One run per state at a time. The state lock backs this up. |

### 11.3 Security checklist

- [ ] State bucket: versioned, encrypted, private, access limited to the pipeline role and a small admin group
- [ ] No secrets in code, tfvars or logs. Variables that hold secrets are `sensitive = true`.
- [ ] Least-privilege IAM for the Terraform role, with different roles per environment and for plan versus apply
- [ ] `allowed_account_ids` set on every provider
- [ ] Encryption at rest and in transit enabled by default in modules
- [ ] No `0.0.0.0/0` on admin ports. Scanners run in CI.
- [ ] `prevent_destroy` on stateful resources (databases, state buckets, KMS keys)
- [ ] Providers and modules pinned, lock file committed
- [ ] Console write access restricted, so drift is the exception

---

## 12. Interview preparation

### 12.1 Concept questions: short, accurate answers

| Question | Answer to give |
|---|---|
| What is Terraform and how is it different from Ansible? | Terraform is a **declarative** provisioning tool that builds a dependency graph and tracks **state**. Ansible is mostly **procedural** configuration management for what runs *on* servers. They often work together. |
| Explain `init`, `plan`, `apply`. | `init` downloads providers and modules and configures the backend. `plan` refreshes, diffs desired against state, and shows the actions. `apply` executes them and updates state. |
| What is state and why does it matter? | It maps config addresses to real resource IDs and attributes. Terraform needs it to know what it owns, to compute diffs, and to order destroys. It needs remote storage and locking for teams. |
| How do you handle state in a team? | Remote backend (S3 with locking), encryption, versioning, one state per stack and environment, least-privilege access, CI-only applies. |
| What happens if state is lost or corrupted? | Restore from bucket versioning. Otherwise re-import resources one by one (`import` blocks), which is why backups matter. |
| `count` vs `for_each`? | `count` tracks by index and shifts when the list changes. `for_each` tracks by key, so changes are isolated. Use `for_each` for anything with identity, `count` for on/off or N identical copies. |
| What are the limits of `for_each`? | Keys must be known at plan time. It accepts a map or a set of strings, not a list. |
| What is `depends_on` for? | Hidden dependencies that attribute references do not reveal. Avoid when a reference would do. |
| What does `lifecycle` offer? | `create_before_destroy`, `prevent_destroy`, `ignore_changes`, `replace_triggered_by`, `precondition` and `postcondition`. |
| What is a provider? | A plugin that implements CRUD for one API. Terraform Core talks to it over gRPC. Versions are pinned with `required_providers` and the lock file. |
| Resource vs data source? | A resource is created and managed. A data source is a read-only lookup. |
| How do you share values between modules? | Child **outputs** to parent, parent passes into another child as **variables**. Across stacks use remote state or a parameter store. |
| What are modules? | Reusable directories with inputs and outputs. The root module is the entry point. Pin versions. |
| How do you manage multiple environments? | Separate directories or state keys per environment, shared modules, per-environment variables, separate credentials. Workspaces for short-lived copies. |
| How do you manage secrets? | Never in code. Sensitive variables, secret managers, provider-managed passwords, ephemeral values. Remember the state contains plaintext. |
| What is drift and how do you handle it? | Real infrastructure differing from state or code. Detect with `plan` or scheduled runs. Revert with `apply`, or accept in code. |
| How do you import existing infrastructure? | An `import` block (1.5+) with `to` and `id`, then plan and apply. Optionally `-generate-config-out`. |
| How do you rename a resource without destroying it? | A `moved` block (or `state mv`). |
| What does `terraform taint` do and what replaced it? | It marks a resource for recreation. It is deprecated in favour of `apply -replace=ADDRESS`. |
| Explain `sensitive = true`. | It hides values from CLI output. It does **not** encrypt or remove them from state. |
| What is the `.terraform.lock.hcl` file? | It records the exact provider versions and hashes selected by `init`, so every run uses the same binaries. Commit it. |
| `terraform refresh` today? | Deprecated as a standalone command. Use `plan -refresh-only` and `apply -refresh-only`. |
| How do you avoid accidental destroy? | Read the plan, use `prevent_destroy`, protected branches, approval gates, and policy checks on the plan JSON. |
| Terraform vs OpenTofu? | OpenTofu is the open-source fork of Terraform (MPL-licensed, Linux Foundation). The language is largely the same, with some different newer features. |
| Terraform vs CloudFormation / Pulumi? | Terraform is cloud-agnostic and has a large provider ecosystem. CloudFormation is AWS-only and managed. Pulumi uses general-purpose languages. |

### 12.2 Coding-round exercises, with solutions

#### Exercise 1: Create buckets from a list, with versioning

> Given `["logs", "assets", "backups"]`, create three private, versioned buckets.

```hcl
variable "bucket_names" {
  type    = list(string)
  default = ["logs", "assets", "backups"]
}

resource "aws_s3_bucket" "this" {
  for_each = toset(var.bucket_names)
  bucket   = "acme-${each.key}"
}

resource "aws_s3_bucket_versioning" "this" {
  for_each = aws_s3_bucket.this
  bucket   = each.value.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  for_each = aws_s3_bucket.this

  bucket                  = each.value.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Say out loud: `toset` converts the list because `for_each` does not take a list. Keys are static strings. Chaining `for_each` over `aws_s3_bucket.this` reuses its keys.

#### Exercise 2: Dynamic security group rules

> Open a configurable list of ports to configurable CIDRs.

Use the `dynamic "ingress"` block from section 6.7. Mention the alternative of separate `aws_vpc_security_group_ingress_rule` resources with `for_each`, which avoids rule churn and is the modern recommendation.

#### Exercise 3: Conditional resource

> Create a bastion host only in `prod`, and output its IP safely.

```hcl
resource "aws_instance" "bastion" {
  count         = var.env == "prod" ? 1 : 0
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.nano"
}

output "bastion_ip" {
  value = one(aws_instance.bastion[*].public_ip) # null when count = 0
}
```

`one()` returns the single element, or `null` for an empty list, so there is no index error when `count = 0`.

#### Exercise 4: Transform a list of objects into a map

> Input is a list of users with a `team`. Produce a map of team to usernames.

```hcl
variable "users" {
  type = list(object({
    name = string
    team = string
  }))
}

locals {
  users_by_team = { for u in var.users : u.team => u.name... }
}
```

The `...` is the grouping mode. Without it, duplicate keys cause an error.

#### Exercise 5: Refactor `count` to `for_each` safely

> A list-based `count` resource must become `for_each` without recreating anything.

```hcl
moved {
  from = aws_instance.web[0]
  to   = aws_instance.web["api"]
}

moved {
  from = aws_instance.web[1]
  to   = aws_instance.web["worker"]
}
```

Then change the resource to `for_each` and run `plan`. It must show **moves, not replacements**.

#### Exercise 6: Write a module interface

> Design a module that creates an encrypted S3 bucket.

Variables: `name` (string), `versioning` (bool, default true), `tags` (map, default empty), `kms_key_arn` (optional string, default null). Outputs: `id`, `arn`. Defaults: public access blocked, encryption on, `validation` that the name is 3–63 characters. Explain: no `provider` block, pin `required_providers`, README generated by `terraform-docs`.

#### Exercise 7: Debug an error

| Error | Cause | Fix |
|---|---|---|
| `Invalid for_each argument ... keys derived from resource attributes that cannot be determined until apply` | Keys depend on an unknown value (an ID) | Make keys static (names), or create the dependency in a separate apply, or use a map keyed by input |
| `Cycle: aws_security_group.a, aws_security_group.b` | Two resources reference each other | Use separate `aws_vpc_security_group_*_rule` resources |
| `Error acquiring the state lock` | A concurrent run, or a crashed run left a lock | Wait. If it is stale, `terraform force-unlock <id>` after confirming no run is active. |
| `Provider produced inconsistent result after apply` | A provider bug or an eventual-consistency issue | Re-run apply, upgrade the provider |
| `Variables not allowed` in a backend block | Backends are evaluated before variables | Use `-backend-config` |
| `Unsupported argument` / `Unsupported block type` | A wrong name, or inline versus separate resource confusion | Check the provider docs for the version you pinned |
| Plan wants to **replace** a resource unexpectedly | A ForceNew argument changed, or an `ignore_changes` is missing | Read the `# forces replacement` line, fix the cause |
| `Error: Invalid index` with `count = 0` | Indexing `[0]` on an empty list | Use `one()`, `try()` or a `splat` expression |

#### Exercise 8: Whiteboard design

> Design the Terraform for a web app in two environments.

Answer in this order (this shows structure, which interviewers value): requirements → stacks (bootstrap, network, data, app) → state (S3, one per stack and environment, locking) → modules (vpc, alb, ecs or asg, rds) → environments (directories plus variables, separate accounts) → secrets → CI/CD (plan on PR, gated apply, OIDC) → testing and policy → how you roll back (git revert plus apply, state versioning).

### 12.3 Common gotchas worth mentioning

1. A secret marked `sensitive` is **still in state**.
2. `count` with a list causes index shifting, so prefer `for_each`.
3. `for_each` keys must be known during plan.
4. Changing a ForceNew argument destroys and recreates the resource (look for `-/+`).
5. A backend cannot use variables.
6. `depends_on` on a module can make everything inside it unknown until apply.
7. `terraform destroy` removes the lock-protected resources too, unless they have `prevent_destroy`.
8. `ignore_changes` hides real drift, so use it narrowly.
9. `-target` leaves state and config out of sync with what the code describes.
10. `uuid()`, `timestamp()` change on each run and cause permanent diffs. Use `plantimestamp()` or avoid them.
11. Deleting a `resource` block deletes the real resource. To keep it, use a `removed` block.
12. Inline blocks (`ingress {}` in a security group) and separate rule resources must **not** be mixed for the same security group.

### 12.4 How to behave in a live coding round

| Do | Why |
|---|---|
| Ask clarifying questions first (cloud, environment, constraints) | Shows you plan before you code |
| Start with `terraform { required_providers }`, variables, then resources | Shows structure and discipline |
| Name things well, and add types and descriptions to variables | Signals production habits |
| Prefer `for_each` and explain why | A common probing point |
| Mention state, locking, secrets and tags without being asked | Shows operational thinking |
| Run `fmt` and `validate` mentally, and read the plan aloud | Shows you check before apply |
| State trade-offs ("count would be simpler, but...") | Seniors reason about trade-offs |
| If stuck on syntax, describe the intent and the doc you would check | Honesty beats guessing |

---

## 13. Troubleshooting and cheatsheet

### 13.1 Debugging

```bash
TF_LOG=DEBUG terraform plan 2> debug.log   # verbose logs (TRACE is the most detailed). Logs can contain secrets
terraform console                          # evaluate expressions against the current state
terraform graph | dot -Tsvg > graph.svg    # dependency graph (needs Graphviz)
terraform show -json tfplan | jq .         # inspect a saved plan
terraform providers                        # which providers each module requires
terraform validate -json
```

### 13.2 Command cheatsheet

| Task | Command |
|---|---|
| Format | `terraform fmt -recursive` |
| Initialize and upgrade providers within constraints | `terraform init -upgrade` |
| Reconfigure backend | `terraform init -reconfigure` or `-migrate-state` |
| Plan to a file | `terraform plan -out=tfplan` |
| Plan for destroy | `terraform plan -destroy` |
| Apply a saved plan | `terraform apply tfplan` |
| Recreate one resource | `terraform apply -replace=ADDR` |
| List and inspect state | `terraform state list`, `state show ADDR` |
| Show outputs | `terraform output [-json] [name]` |
| Workspaces | `terraform workspace list / new / select` |
| Import (CLI) | `terraform import ADDR ID` (prefer the `import` block) |
| Test | `terraform test` |

### 13.3 Block cheatsheet

| Block | Purpose |
|---|---|
| `terraform { }` | CLI version, providers, backend |
| `provider "x" { }` | Configure a plugin |
| `resource "type" "name" { }` | Managed object |
| `data "type" "name" { }` | Read-only lookup |
| `variable "x" { }` | Input |
| `locals { }` | Computed values |
| `output "x" { }` | Output |
| `module "x" { }` | Call a child module |
| `moved { }` / `import { }` / `removed { }` | Declarative refactoring |
| `check { }` | Non-blocking assertions |
| `lifecycle { }` (inside resource) | Replacement and protection behaviour |
| `dynamic "x" { }` (inside resource) | Generate repeated nested blocks |

### 13.4 Study plan for the interview

| Day | Focus | Practice |
|---|---|---|
| 1 | Mental model, HCL syntax, first config | Re-type section 4 from memory |
| 2 | Variables, locals, outputs, data sources | Build the section 5 variables with validation |
| 3 | `count` vs `for_each`, `for` expressions, `dynamic` | Do exercises 1–4 without looking |
| 4 | State, backends, `moved`, `import` | Create an S3 backend, migrate state, do a `moved` refactor |
| 5 | Modules | Write the VPC module, call it twice, add a test |
| 6 | CI/CD, security, multi-environment layout | Sketch the pipeline and the layout on paper |
| 7 | Mock interview | Do exercise 8 aloud, then review section 12.1 |

---

### Final mental checklist before you write any Terraform

1. **What is the blast radius** of this state?
2. **What are the inputs and outputs** of this module?
3. **Are all versions pinned** (Terraform, providers, modules)?
4. **Are names, tags and defaults** secure and consistent?
5. **Where are the secrets**, and what ends up in state?
6. **Does the plan** show only the changes I expect?
7. **Can I roll back** (git revert, state versioning, `prevent_destroy`)?


