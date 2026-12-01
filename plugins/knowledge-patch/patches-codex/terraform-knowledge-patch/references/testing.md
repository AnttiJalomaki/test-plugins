# Terraform and OpenTofu Testing

## Test inputs, expressions, and provider configuration

### Terraform: Expressions in test provider configurations

Attribution: `terraform-1.7.0`.

In `.tftest.hcl`, provider configurations can use test-file variables and outputs of earlier runs such as `run.setup.region`. Functions are available in `provider` and `variables` blocks, with a crash fix for file-level `variables` expressions in 1.7.1.

```hcl
variables {
  region = "US-WEST-2"
}

provider "aws" {
  region = lower(var.region)
}

run "check_configuration" {
  command = plan
}
```

### Terraform: Test-directory variable files

Attribution: `terraform-1.7.0`.

`terraform test` automatically loads `terraform.tfvars` from the test directory for tests in that directory. This automatic loading works on Windows starting in 1.7.4.

### Terraform: Test file variables can refer to global inputs

Attribution: `terraform-1.8.0`.

A file-level `variables` block in a Terraform test can derive values from global test inputs. For a module with `environment` and `name` input variables, set `environment` in `terraform.tfvars` and derive `name` in the test file.

```hcl
# terraform.tfvars
environment = "staging"

# tests/naming.tftest.hcl
variables {
  name = "${var.environment}-test"
}

run "check_name" {
  command = plan
}
```

### Terraform: Environment inputs in Terraform tests

Attribution: `terraform-1.8.0`.

Terraform 1.8.2 restores environment-supplied input variables for modules under test.

### OpenTofu: Test run outputs as inputs

Attribution: `opentofu-1.7.0`.

A test run's `variables` block can pass an earlier run's output as an input to the module under test. OpenTofu 1.7.1 fixes access to outputs from modules with no resources.

```hcl
run "use_setup" {
  variables {
    name = run.setup.name
  }
}
```

### Terraform: Dynamic sensitivity in Terraform tests

Attribution: `terraform-1.9.0`.

A test `run` can pass a sensitive value to a module input and preserve its sensitivity when the receiving variable uses the default `sensitive = false`.

### Terraform: Provider requirements for tests

Attribution: `terraform-1.9.0`.

Move provider version constraints from `.tftest.hcl` provider blocks into `required_providers` in the configuration under test. Terraform 1.9 also fixes registry address resolution for third-party providers configured in test files.

```hcl
terraform {
  required_providers {
    github = {
      source  = "integrations/github"
      version = "~> 6.0"
    }
  }
}
```

### OpenTofu: Type defaults for test variables

Attribution: `opentofu-1.8.0`.

Starting in 1.8.7, `tofu test` applies type defaults to variables declared in test files.

### OpenTofu: Test provider configuration from run outputs

Attribution: `opentofu-1.10.0`.

A test file's `provider` block can configure a provider from an earlier run's output, for example `region = run.setup.region`.

### Terraform: External variable declarations in test files

Attribution: `terraform-1.13.0`.

Declare an external test input in the `.tftest.hcl` file with a `variable` block. Declarations are optional, but complex external values can produce diagnostics without them when upgrading to 1.13.

```hcl
# main.tf
variable "name" {
  type = string
}

# tests/naming.tftest.hcl
variable "settings" {
  type = object({ name = string })
}

variables {
  name = var.settings.name
}

run "check_name" {
  command = plan
}
```

```sh
terraform test -var='settings={name="demo"}'
```

### Terraform: Run outputs in file-level test variables

Attribution: `terraform-1.13.0`.

A test file's top-level `variables` block can refer to outputs from earlier runs and to other variables. If `run "setup"` produces an output named `name`, later runs that accept that input can use the following file-level assignment.

```hcl
variables {
  name = run.setup.name
}
```

### OpenTofu: Functions in test scenario variables

Attribution: `opentofu-1.11.0`.

Variable expressions in OpenTofu test scenarios can now call functions.

### Terraform: Optional ephemeral test values

Attribution: `terraform-1.16.0`.

A test can leave optional ephemeral values unset at plan time.

### Terraform: Deprecated outputs in tests

Attribution: `2026-10-hashicorp-terraform-release-notes`.

Starting in Terraform 1.16.6, a module under test can use deprecated outputs.

## Mocks and targeted overrides

### Terraform: Mock provider aliases and computed defaults

Attribution: `terraform-1.7.0-guide`.

A test file can define real and mock configurations for the same provider and select the mock by alias in a run. Set `defaults` in `mock_resource` to supply a computed value for every resource of that type, with Terraform generating the remaining computed values.

```hcl
provider "aws" {
  region = "us-east-1"
}

mock_provider "aws" {
  alias = "fake"

  mock_resource "aws_s3_bucket" {
    defaults = {
      arn = "arn:aws:s3:::test-bucket"
    }
  }
}

run "with_mock" {
  providers = {
    aws = aws.fake
  }
}
```

### Terraform: Scope of test overrides

Attribution: `terraform-1.7.0-guide`.

Overrides can target individual managed resource, data source, or child module instances with either real or mock providers. Put an override at the top level of the test file to share it across runs, or inside a `run` block to limit it to that scenario.

```hcl
run "with_database_endpoint" {
  override_module {
    target = module.database
    outputs = {
      endpoint = "db.test:3306"
    }
  }
}
```

### OpenTofu: Provider mocking in OpenTofu tests

Attribution: `opentofu-1.8.0`.

OpenTofu 1.8 adds `mock_provider` with `mock_resource` and `mock_data`, plus `override_resource`, `override_data`, and `override_module` for targeted test values. For mock compatibility, 1.8.6 relaxes mock and override type validation, 1.8.7 generates `null` for dynamically typed values, 1.8.10 fixes structural attributes, and 1.8.11 corrects mock resource reads.

### OpenTofu: Overrides scoped to a mock provider

Attribution: `opentofu-1.9.0`.

Put `override_resource` or `override_data` inside `mock_provider` to scope the override to that mock. This test-file fragment targets a configured `aws_s3_bucket.logs` resource.

```hcl
mock_provider "aws" {
  override_resource {
    target = aws_s3_bucket.logs
    values = { arn = "arn:aws:s3:::example-logs" }
  }
}
```

### OpenTofu: Invalid mock and override fields

Attribution: `opentofu-1.9.0`.

Invalid fields in mocks or overrides now fail `tofu test` with errors.

### Terraform: Plan-time mock and override values

Attribution: `terraform-1.11.0`.

Set `override_during = plan` in a `.tftest.hcl` mock or override so a run with `command = plan` can use its values. The default is `override_during = apply`. This example targets a configured `aws_s3_bucket.assets` resource.

```hcl
mock_provider "aws" {}

run "plan_assets" {
  command = plan

  override_resource {
    target          = aws_s3_bucket.assets
    values          = { arn = "arn:aws:s3:::example-assets" }
    override_during = plan
  }
}
```

### OpenTofu: Iterated mock providers

Attribution: `opentofu-1.11.0`.

A `mock_provider` in a test scenario can use `for_each` to provide mock instances of an aliased provider.

```hcl
mock_provider "aws" {
  alias    = "regional"
  for_each = toset(["us-east-1", "us-west-2"])
}
```

### OpenTofu: Provider schemas in test mocks

Attribution: `opentofu-1.11.0`.

Generated mock values follow provider schemas more closely. Check existing mocks and overrides against the schema if tests that previously accepted their values now fail.

### Terraform: Functions in test mocks

Attribution: `terraform-1.15.0`.

Terraform test mock blocks can call functions when building mock values. For example, a test of a module using `random_id` can set this mock default.

```hcl
mock_provider "random" {
  mock_resource "random_id" {
    defaults = { hex = lower("CAFE") }
  }
}
```

### Terraform: Test mocks for ephemeral resources

Attribution: `2026-10-hashicorp-terraform-release-notes`.

In Terraform 1.17.0, `mock_provider` can supply ephemeral resource values during `terraform test`.

## State selection, parallelism, and teardown

### Terraform: State selection for test runs

Attribution: `terraform-1.11.0`.

Set `state_key` on a test `run` block to select the state it uses. Runs with the same key share state, while different keys let runs against the same configuration use separate state.

```hcl
run "create_primary" {
  state_key = "primary"
}

run "create_secondary" {
  state_key = "secondary"
}
```

### Terraform: Parallel test runs

Attribution: `terraform-1.12.0`.

Set `parallel = true` in the `test` block to opt in across the test file, or set it on individual `run` blocks. Runs can overlap when they use separate state and neither depends on the other's outputs.

```hcl
test {
  parallel = true
}

run "plan_primary" {
  command   = plan
  state_key = "primary"
}

run "plan_secondary" {
  command   = plan
  state_key = "secondary"
}
```

### Terraform: Parallel operations within a test run

Attribution: `terraform-1.12.0`.

Use `terraform test -parallelism=4` to limit each test run's plan or apply to four concurrent operations.

### Terraform: Reverse-order test cleanup

Attribution: `terraform-1.7.0`.

`terraform test` destroys infrastructure in reverse `run` block order. It skips destruction for runs with no infrastructure to destroy, such as data-only verification runs.

### OpenTofu: Test state on cleanup failure

Attribution: `opentofu-1.7.0`.

`tofu test` writes a state file when it fails to clean up resources, so you can identify and remove the remaining infrastructure. OpenTofu 1.7.4 also confines automatically loaded test-directory tfvars to test runs.

### OpenTofu: Test outputs after module destruction

Attribution: `opentofu-1.8.0`.

Starting in 1.8.8, `tofu test` clears the outputs of destroyed modules between runs.

### Terraform: Parallel test teardown

Attribution: `terraform-1.13.0`.

Terraform 1.13 can execute test teardown operations in parallel. Terraform 1.13.2 fixes cleanup execution order.

### Terraform: Test cleanup for protected resources

Attribution: `terraform-1.14.0`.

`terraform test` ignores `lifecycle.prevent_destroy` during cleanup, so it can destroy resources created by the test even if they have that protection enabled.

### Terraform: Alpha-only test state and cleanup

Attribution: `terraform-1.15.0`.

In alpha builds, a `backend` block inside a test `run` block lets that run load state from the configured backend. Set `skip_cleanup = true` at the test-file or run level to retain the run's state under `.terraform`. Failed cleanups also save state and a manifest there. Run `terraform test cleanup` to retry cleanup of the saved local state.

### Terraform: Resources retained by tests

Attribution: `terraform-1.16.0`.

When `skip_cleanup` is set, `terraform test` reports which resources the run left behind.

## Module selection and dependency initialization

### Terraform: Initialization in test-only directories

Attribution: `terraform-1.12.0`.

`terraform init` can initialize a directory containing Terraform tests even when all configuration under test lives in other directories.

### OpenTofu: Remote modules in tests

Attribution: `opentofu-1.10.0`.

In a `.tftest.hcl` run, the nested `module` block accepts a remote source. For example, set `source = "git::https://git.example.com/infra/test-fixtures.git?ref=v1.0.0"` in that block to run against a versioned test fixture.

### Terraform: Dependency locks for test providers

Attribution: `terraform-1.14.0`.

Starting in 1.14.1, `terraform providers lock` includes providers required only by `terraform test`.

### Terraform: Dynamic module sources in Terraform tests

Attribution: `terraform-1.16.1`.

A `module` block in a Terraform test run can select a module that uses dynamically evaluated `source` arguments for its child modules.

## Diagnostics, reports, and ephemeral outputs

### Terraform: JUnit XML reports from Terraform tests

Attribution: `terraform-1.11.0`.

The `terraform test -junit-xml` option is generally available. Use it to write a JUnit report for a CI job to collect.

```sh
terraform test -junit-xml=test-results.xml
```

### Terraform: Test file diagnostics in JUnit reports

Attribution: `terraform-1.15.0`.

File-level errors now appear in skipped test elements in the JUnit XML report, where CI systems can detect test file validation failures.

### Terraform: Unmet expected failures in tests

Attribution: `terraform-1.12.0`.

When a run misses a failure listed in `expect_failures`, Terraform reports that run as failed and continues to subsequent tests.

### Terraform: Exit status for an empty test suite

Attribution: `terraform-1.13.0`.

Terraform 1.13.0 can return a nonzero exit status when `terraform test` finds zero tests. Terraform 1.13.1 restores the successful exit status for an empty suite.

### Terraform: Expected diagnostics in verbose tests

Attribution: `terraform-1.14.0`.

Run `terraform test -verbose` to see diagnostics the test expected, such as those checked with `expect_failures`.

### Terraform: Ephemeral root outputs in tests

Attribution: `terraform-1.14.0`.

Starting in 1.14.1, a root module under `terraform test` can declare outputs with `ephemeral = true`.

### Terraform: Invalid provider configurations in tests

Attribution: `terraform-1.14.0`.

Starting in 1.14.6, `terraform test` returns an error when a provider configuration is invalid.

### Terraform: Test filter diagnostics

Attribution: `terraform-1.16.0`.

`terraform test` emits a warning if a file named by `-filter` does not exist.
