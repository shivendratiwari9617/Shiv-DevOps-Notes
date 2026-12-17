# 25. Infrastructure as Code on AWS (CloudFormation, Terraform, CDK)

## Main Service – Infrastructure as Code (IaC)
IaC defines infrastructure **declaratively in version-controlled code**, so environments are **reproducible, reviewable, testable and auditable**. **AWS CloudFormation** is AWS's native IaC engine (templates → **stacks**, managed state, rollback, StackSets across accounts/regions). **AWS CDK** lets you write infrastructure in real programming languages (TypeScript, Python, Java, C#, Go) that **synthesizes to CloudFormation**. **Terraform** (and its open-source fork **OpenTofu**) is the multi-cloud standard that uses **providers, a plan/apply workflow and a state file** (stored remotely, e.g., S3). Product companies typically use **Terraform (or CDK) for infrastructure** and **GitOps/Helm for in-cluster workloads**, all deployed through CI/CD with approvals.

---

## Entities and Sub-Entities

### AWS CloudFormation

#### 1. Template and Template Sections
- JSON/YAML with sections: **`Parameters`** (inputs, types, constraints, `AllowedValues`, `NoEcho`), **`Mappings`** (static lookup tables), **`Conditions`** (`Fn::If`, environment toggles), **`Transform`** (SAM, `AWS::Include`, `AWS::LanguageExtensions`), **`Resources`** (the only required section), **`Outputs`** (values/exports), plus `Metadata` and `Rules`.
- **Intrinsic functions**: `Ref`, `Fn::GetAtt`, `Fn::Sub`, `Fn::Join`, `Fn::Select`, `Fn::FindInMap`, `Fn::ImportValue`, `Fn::If`, `Fn::Cidr`; **pseudo parameters** (`AWS::Region`, `AWS::AccountId`, `AWS::StackName`); **dynamic references** (`{{resolve:secretsmanager:...}}`, `{{resolve:ssm:...}}`) keep secrets out of templates.

#### 2. Stack, Change Sets and Lifecycle
- A **stack** is the deployed unit (a collection of resources managed together). **Change sets** preview what an update will **add/modify/replace/remove** (watch for **`Replacement: True`** on stateful resources such as RDS/DynamoDB) before executing. States: `CREATE_COMPLETE`, `UPDATE_ROLLBACK_COMPLETE`, `ROLLBACK_COMPLETE` (must delete and recreate), `UPDATE_ROLLBACK_FAILED` (fix and **Continue update rollback**).
- **Failure handling**: automatic rollback (default) vs **preserve successfully provisioned resources** (for debugging). **Termination protection** and **stack policies** (block updates to critical resources) prevent accidents, and **service roles** let CloudFormation act with a limited role rather than the user's permissions.

#### 3. Resource Policies: DeletionPolicy, UpdateReplacePolicy, DependsOn
- **`DeletionPolicy`** (`Delete`, `Retain`, `Snapshot` for RDS/EBS) and **`UpdateReplacePolicy`** protect data on stack deletion or resource replacement. Use `Retain`/`Snapshot` for databases, S3 buckets and KMS keys.
- **`DependsOn`** for explicit ordering (implicit via `Ref/GetAtt`), **`CreationPolicy`/`cfn-signal`** (wait for the instance bootstrap) and **`UpdatePolicy`** (ASG rolling update/replacing update with min in service).

#### 4. Nested Stacks, Cross-Stack References and Modules
- **Nested stacks** (`AWS::CloudFormation::Stack`) compose reusable templates under a parent (and bypass the 500-resource limit per stack), **cross-stack references** via `Export`/`Fn::ImportValue` (creates a hard dependency that blocks changes/deletion of the exporting stack, so prefer SSM parameters or stack outputs passed by CI for loose coupling).
- **CloudFormation Registry** (public/private resource types and **modules**) and **Hooks** (proactive checks that block non-compliant resources before provisioning, e.g., unencrypted S3), **custom resources** (Lambda-backed logic for anything CloudFormation can't do).

#### 5. StackSets (Multi-Account, Multi-Region)
- **StackSets** deploy a template to **many accounts/regions** from a central admin account, with **service-managed permissions** (AWS Organizations integration, **automatic deployment to new accounts in OUs**) or self-managed roles (`AWSCloudFormationStackSetAdministrationRole`/`ExecutionRole`).
- Operation preferences: **max concurrent accounts, failure tolerance, region order**. Used for org-wide baselines (IAM roles, Config rules, GuardDuty enrolment, logging, SCP-related resources), and Control Tower uses them for customizations.

#### 6. Drift Detection, Import and IaC Generator
- **Drift detection** compares the real resource properties with the template (`IN_SYNC`/`DRIFTED`). **Resource import** brings existing resources under a stack (needs `DeletionPolicy` and identifiers), and the **IaC generator** scans the account and **generates templates** from existing resources for adoption.
- Fix drift by reverting manual changes (preferred), or update the template to match, and block console changes in prod with SCPs/roles.

#### 7. Linting, Testing and Deployment Tooling
- **cfn-lint** (syntax/best practice), **cfn-guard** (policy-as-code rules), **TaskCat** (multi-region test deployments), **`aws cloudformation deploy`** (create/update change set in one command), **SAM CLI** (`sam build/deploy`) for serverless, and pipelines through **CodePipeline's CloudFormation actions** or GitHub Actions OIDC.
- Limits: 500 resources per stack (use nested stacks/splits), 200 parameters, **template size 1 MB from S3** (51,200 bytes when passed inline).

### Terraform on AWS

#### 8. Core Concepts: Providers, Resources, Data Sources, Variables
- **Provider** (`hashicorp/aws`) configured with region and **`assume_role`** (multi-account) and **`default_tags`**, **resources** (`aws_vpc`), **data sources** (read existing, e.g., `aws_ami`), **variables** (typed, validated), **locals**, **outputs**, **`count`/`for_each`**, dynamic blocks, and **`lifecycle`** (`prevent_destroy`, `create_before_destroy`, `ignore_changes`).
- Workflow: **`init`** (providers/backends) → **`fmt`/`validate`** → **`plan`** (diff against state and reality) → **`apply`** → **`destroy`**. Plans can be saved (`-out`) and applied exactly as reviewed.

#### 9. Remote State, Locking and State Hygiene
- **State** maps config to real resources and may contain **sensitive values**, so store it in an **S3 backend** with **versioning, SSE-KMS encryption, Block Public Access, a restrictive bucket policy**, and **locking** (**DynamoDB table with `LockID`**, or the newer **S3 native lock file** with `use_lockfile = true`). Never commit state to Git.
- **Layout** for small blast radius: separate state per **environment and component** (network, data, app) rather than one giant state, with `terraform_remote_state` or SSM/outputs to pass values. Operations: `state mv/rm`, **`moved` blocks** (refactoring), **`import` blocks** (adopt resources), and `-refresh-only` (drift).

#### 10. Modules, Registries and Patterns
- **Modules** package reusable infrastructure (`module "vpc" { source = "terraform-aws-modules/vpc/aws" version = "~> 5.0" }`), with inputs/outputs, **semantic versioning**, and a **private module registry/Git tags**. Keep modules opinionated but small, and compose them in "stacks/live" configurations per environment.
- Tools: **Terragrunt** (DRY backends/dependencies), **Atlantis/HCP Terraform/Spacelift** (PR automation, policy, state), **tflint**, **checkov/tfsec/Trivy** (security scan), **Infracost** (cost on PR), **Terratest** (integration tests), `terraform test` (native tests).

#### 11. Multi-Account and Multi-Region Terraform
- Use **provider aliases** (`provider "aws" { alias = "dr" region = "ap-southeast-1" }`) and **`assume_role`** into target accounts from a CI role (no static keys), one pipeline identity per environment, and state per account/region. Control Tower **Account Factory for Terraform (AFT)** vends accounts with baseline customizations.
- Handle **dependencies and ordering** between stacks (network before apps) via pipeline stages or Terragrunt `dependency` blocks.

### AWS CDK

#### 12. CDK Concepts: App, Stack, Constructs (L1/L2/L3)
- An **App** contains **Stacks** (each = one CloudFormation stack), which contain **Constructs**: **L1** (`CfnBucket`, 1:1 with CloudFormation), **L2** (curated, sensible defaults and helper methods like `bucket.grantRead(role)`), **L3 patterns** (e.g., `ApplicationLoadBalancedFargateService`). You can write loops, conditionals, classes and unit tests in a real language.
- Commands: `cdk init`, **`cdk synth`** (to CloudFormation template), **`cdk diff`**, **`cdk deploy`**, `cdk destroy`, `cdk bootstrap`. **Aspects** apply cross-cutting rules (tags, compliance via **cdk-nag**), **context** for environment lookups, **escape hatches** to override L1 properties.

#### 13. CDK Bootstrap, CDK Pipelines and Testing
- **`cdk bootstrap`** creates the **CDKToolkit stack** per account/region (S3 staging bucket for assets, ECR repo for images, IAM roles for deploy/file-publishing/lookups), and trusted accounts for cross-account deploys. **CDK Pipelines** is a **self-mutating** CodePipeline (updates itself from the repo, then deploys stages/stacks across accounts).
- Testing: **fine-grained assertions** and **snapshot tests** (`aws-cdk-lib/assertions`), plus integration tests, and **cdk-nag** for security checks, with **`cdk diff` in PR** checks.

#### 14. Choosing Between CloudFormation, CDK and Terraform
- **CloudFormation**: native, day-0 service support, managed state/rollback, StackSets, no extra tooling or state to manage, but verbose and AWS-only. **CDK**: expressive and productive for developer-centric teams, high-level constructs, still CloudFormation under the hood (same limits/rollback). **Terraform/OpenTofu**: **multi-cloud**, large ecosystem/modules, strong plan/diff, but you manage state/locking and can lag on brand-new AWS features (though AWS provider support is fast, and the `awscc` provider mirrors CloudFormation).
- A common product-company setup: **Terraform for platform/infrastructure (VPCs, EKS, RDS, IAM)**, **CDK/SAM for serverless apps** owned by app teams, and **StackSets/Control Tower** for org baselines.

#### 15. IaC Governance and Security
- **Policy as code** (OPA/Conftest, cfn-guard, Checkov, Sentinel, CloudFormation Hooks) in CI, **least-privilege deployment roles** (OIDC; separate plan (read) and apply roles), **no secrets in code or state** (use Secrets Manager/SSM references, `sensitive`, dynamic references), **PR reviews + approvals for prod**, **drift detection** schedules, tagging standards (`default_tags`/CDK Aspects), and **SCPs/permissions** that prevent manual changes in prod (read-only for humans).
- Supply chain: pin provider and module versions with lock files (`.terraform.lock.hcl`), use trusted registries, and scan modules.

---

## Interview Questions – Product-Company Mindset

**Q1. How do you create a CloudFormation stack from the console, and how do you update it safely? Step by step.**
**A:** **CloudFormation → Create stack → With new resources (standard)** → **Template source: Upload a template file** (or an S3 URL) → **Next** → enter the **Stack name** and **Parameters** → **Next → Configure stack options**: **Tags**, **Permissions (IAM role)**, **Stack failure options** (*Roll back all stack resources* or *Preserve successfully provisioned resources* for debugging), **Termination protection: Activated** → **Next → Review**, tick **"I acknowledge that CloudFormation might create IAM resources"** → **Submit**, and watch the **Events** tab. To update: open the stack → **Stack actions → Create change set for current stack** → upload the new template → review the **Changes** (look for `Replacement: True`) → **Execute change set**.

**Q2. How do you set up a production-ready Terraform remote state on AWS? Step by step.**
**A:** In a dedicated **state/tooling account**: **S3 → Create bucket** (`acme-tfstate-prod`) with **Block Public Access**, **Versioning enabled**, **Default encryption SSE-KMS (CMK)**, a bucket policy limiting access to the CI/admin roles and `aws:SecureTransport`, and **lifecycle for old versions**. For locking, create a **DynamoDB table** (`terraform-locks`, partition key **`LockID` (String)**, on-demand), or use `use_lockfile = true` with the S3 native lock in newer Terraform. Configure the backend: `terraform { backend "s3" { bucket = "..." key = "prod/network/terraform.tfstate" region = "..." encrypt = true kms_key_id = "..." dynamodb_table = "terraform-locks" } }`, then `terraform init`. Grant the CI role (via OIDC) only the state key prefix it needs, and split **state per environment/component**.

**Q3. Terraform state is locked or corrupted. What do you do?**
**A:** **Locked**: confirm that no run is active (CI job/other engineer), then `terraform force-unlock <LOCK_ID>` (or delete the stale lock item in DynamoDB/lock file), and never unlock a running apply. **Corrupted/lost**: restore the previous state version from **S3 versioning** (list versions → copy back), then `terraform plan` to see differences. **Drift/missing resources**: `terraform import`/`import` blocks to re-adopt, `state rm/mv` for moved resources, **`moved` blocks** for refactors. Prevention: remote state with versioning + locking, CI-only applies, small states, state backups, and restricted write access.

**Q4. A CloudFormation stack is stuck in `UPDATE_ROLLBACK_FAILED` or `ROLLBACK_COMPLETE`. How do you recover?**
**A:** **`ROLLBACK_COMPLETE`** (a failed *create*): can't update, so **delete the stack and recreate** after fixing the cause (read **Events** for the first `CREATE_FAILED` reason: IAM permission, quota, name conflict, bad parameter). **`UPDATE_ROLLBACK_FAILED`**: a resource couldn't revert (e.g., manually deleted/modified, or a dependency), so open **Stack actions → Continue update rollback**, optionally **skip the failing resources**, and fix the underlying issue (restore the resource or the permission). Then retry with a **change set**. Prevent with change set reviews, stack policies, no console edits, `DeletionPolicy: Retain` for critical resources, and CI deployments using a service role with the right permissions.

**Q5. How do you apply an org-wide baseline (IAM roles, GuardDuty, logging) to 100 accounts? StackSets click by click.**
**A:** In the management/delegated admin account: **CloudFormation → StackSets → Create StackSet** → **Permissions: Service-managed permissions** (requires trusted access with Organizations) → upload the template → **Name/parameters** → **Deployment options: Deploy to organizational units** (select OUs), **Automatic deployment: Activated** (new accounts in the OU get it automatically), **Specify regions** → **Deployment options**: **Maximum concurrent accounts 10%, Failure tolerance 1**, **Region concurrency: Sequential** → **Submit**. Monitor **Operations** and per-account stack instances. Use it for baselines, and Terraform/AFT or Control Tower customizations for account-specific resources, and keep templates idempotent and versioned.

**Q6. CloudFormation vs Terraform vs CDK: how do you choose, and what do you actually use?**
**A:** Evaluate on **team skills, multi-cloud needs, state management, governance and speed of adoption**. **CloudFormation**: zero state to manage, native rollback and StackSets, supports new services on day one, but verbose. **CDK**: developer productivity with real code and constructs, great for serverless/app teams, same engine as CloudFormation. **Terraform**: multi-cloud/SaaS providers (Datadog, GitHub, Cloudflare), huge module ecosystem, strong plan workflow, but state management responsibility. I'd say: Terraform for shared platform and multi-provider, CDK/SAM for app-owned serverless stacks, and StackSets/Control Tower for org-wide baselines, all via CI/CD with policy checks.

**Q7. How do you structure Terraform for multiple environments and accounts?**
**A:** Repo layout: **`modules/`** (versioned reusable building blocks) and **`live/<env>/<account>/<region>/<component>/`** (thin root modules with `terragrunt.hcl` or `backend.tf` + `terraform.tfvars`), so each **(env, region, component)** has its own **state key**. Each environment runs with its **own IAM role via OIDC `assume_role`** into its AWS account, **provider aliases** for multi-region/DR, and pipelines promote changes dev → staging → prod (same module version pinned per environment). Avoid workspaces for hard environment separation (they share the backend/credentials), keep blast radius small, and use `terraform_remote_state`/SSM parameters for cross-stack data.

**Q8. How do you manage secrets and sensitive data in IaC?**
**A:** Don't hardcode secrets. **Terraform**: pass references (`data "aws_secretsmanager_secret_version"`, or better, create the secret container only and set the value out-of-band), mark outputs/variables **`sensitive = true`**, and remember that **state still contains plaintext values** (so encrypt with KMS, restrict state access, and prefer **write-only/ephemeral** arguments in newer versions). For RDS use **`manage_master_user_password = true`** (Secrets Manager managed). **CloudFormation**: **dynamic references** `{{resolve:secretsmanager:...}}`, `NoEcho` parameters, and `ManageMasterUserPassword`. CI uses OIDC (no static keys), and secret scanning guards the repo.

**Q9. How do you do zero-downtime changes with IaC (e.g., replacing an ASG launch template or load balancer)?**
**A:** **Terraform**: `lifecycle { create_before_destroy = true }` with unique name prefixes, ASG **`instance_refresh`** (min healthy %, checkpoints) and target-group attachments, and avoid in-place replacement of ENIs/EIPs used by clients. **CloudFormation**: **`UpdatePolicy: AutoScalingRollingUpdate`** (`MinInstancesInService`, `MaxBatchSize`, `PauseTime`, `WaitOnResourceSignals`) or `AutoScalingReplacingUpdate`, with **`CreationPolicy` + `cfn-signal`**, and **change sets** to catch `Replacement: True`. For stateful resources use **blue/green** (parallel resource + switch DNS/target group), `DeletionPolicy: Snapshot/Retain`, and `prevent_destroy`. Always run the plan/change set in CI and require approval for replacements.

**Q10. How do you bootstrap CDK and build a cross-account CDK Pipeline?**
**A:** In every target account/region run **`cdk bootstrap aws://<acct>/<region> --trust <tooling-acct> --cloudformation-execution-policies arn:aws:iam::aws:policy/<scoped-policy>`**, which creates the **CDKToolkit** stack (S3 asset bucket, ECR repo, deploy/lookup/file-publishing roles). Define a **`CodePipeline` (CDK Pipelines) in the tooling account** with a source (GitHub via CodeConnections), a **synth step** (`npm ci && npx cdk synth`), then **stages** (`pipeline.addStage(new AppStage(...env: staging))`, `ManualApprovalStep` before prod) for each account. The pipeline is **self-mutating** (it updates itself when you change the pipeline code). Use **cdk-nag**, assertion tests and `cdk diff` in PR checks, and scope the execution policies (not AdministratorAccess).

**Q11. How do you bring existing manually created infrastructure under IaC?**
**A:** Inventory with **Resource Explorer/Config**, then adopt incrementally: **Terraform** `import` blocks (`terraform plan -generate-config-out=generated.tf` creates the HCL), `terraform import`, then refine and review the diff until the plan is clean (no changes). **CloudFormation**: **IaC generator** (**CloudFormation → IaC generator → Start a scan → Create template** from the scanned resources), or **Resource import** into an existing stack (with `DeletionPolicy: Retain`). Start with low-risk/stateless resources, protect stateful ones with `prevent_destroy`/`Retain`, and cut over ownership by forbidding console changes (SCP/read-only roles) once imported.

**Q12. How do you test, secure and govern IaC in CI/CD at scale?**
**A:** PR pipeline: format/validate/lint (**tflint, cfn-lint**), **security scan** (**Checkov/Trivy/tfsec/cfn-nag/cdk-nag**), **policy-as-code** (**OPA/Conftest, cfn-guard, Sentinel**) enforcing org rules (encryption, no public buckets, required tags, approved regions), **plan/change-set** output posted to the PR with **Infracost** cost impact, optional **ephemeral environment tests** (Terratest/`terraform test`/TaskCat). Merge pipeline: apply with a **dedicated apply role via OIDC**, protected environment approval for prod, and drift detection nightly (`plan -refresh-only`/CloudFormation drift) with alerts. Govern with module versioning, CODEOWNERS, SCPs preventing out-of-band changes, and audit trails (CloudTrail, pipeline history).
