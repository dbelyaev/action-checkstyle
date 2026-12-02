# Checkstyle for Java

[![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/dbelyaev/action-checkstyle?logo=github&sort=semver)](https://github.com/dbelyaev/action-checkstyle/releases)
[![Test - Reviewers](https://github.com/dbelyaev/action-checkstyle/actions/workflows/test-reviewers.yml/badge.svg)](https://github.com/dbelyaev/action-checkstyle/actions/workflows/test-reviewers.yml)
[![Test - Versions](https://github.com/dbelyaev/action-checkstyle/actions/workflows/test-versions.yml/badge.svg)](https://github.com/dbelyaev/action-checkstyle/actions/workflows/test-versions.yml)
[![Test - Other](https://github.com/dbelyaev/action-checkstyle/actions/workflows/test-other.yml/badge.svg)](https://github.com/dbelyaev/action-checkstyle/actions/workflows/test-other.yml)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/dbelyaev/action-checkstyle/badge)](https://securityscorecards.dev/viewer/?uri=github.com/dbelyaev/action-checkstyle)

Enforce Java code quality standards in your pull requests with automated [Checkstyle](https://github.com/checkstyle/checkstyle) analysis.  
Powered by [reviewdog](https://github.com/reviewdog/reviewdog), this action reports violations as check annotations or inline PR review comments, helping your team keep a consistent code style.

## Features

- **Zero configuration** — works out of the box with Google or Sun coding conventions
- **Flexible reporting** — report as check annotations (`github-pr-check`, `github-check`) or PR review comments (`github-pr-review`)
- **Version control** — pin to any Checkstyle version for reproducible builds
- **Custom rules** — bring your own Checkstyle configuration files
- **Custom checks** — add your own or third-party check JARs with `checkstyle_classpath`
- **Smart filtering** — review only changed lines or entire files
- **Native GitHub integration** — status checks and annotations

## Quick Start

Add this workflow to your repository at `.github/workflows/checkstyle.yml`:

```yaml
name: checkstyle
on: [pull_request]
permissions: {}
jobs:
  checkstyle:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      checks: write
    steps:
      - uses: actions/checkout@v7
      - uses: dbelyaev/action-checkstyle@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

That's it! The action will now analyze Java files in every pull request using Google's coding conventions.

The `permissions` block grants only what the default reporter needs. See [Required Permissions](#required-permissions) for the other reporters.

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Example](#example)
- [Usage](#usage)
  - [Security Note: Pin by Tag or by Hash?](#security-note-pin-by-tag-or-by-hash)
- [Required Permissions](#required-permissions)
- [Input Parameters](#input-parameters)
  - [Checkstyle Parameters](#checkstyle-parameters)
    - [`checkstyle_config`](#checkstyle_config)
    - [`checkstyle_version`](#checkstyle_version)
    - [`checkstyle_classpath`](#checkstyle_classpath)
    - [`workdir`](#workdir)
    - [`properties_file`](#properties_file)
    - [`exclude`](#exclude)
  - [Reviewdog Parameters](#reviewdog-parameters)
    - [`github_token`](#github_token)
    - [`reporter`](#reporter)
    - [`level`](#level)
    - [`filter_mode`](#filter_mode)
    - [`fail_level`](#fail_level)
    - [`reviewdog_flags`](#reviewdog_flags)
- [Contributing](#contributing)
- [Support](#support)
- [License](#license)

## Example

Checkstyle violations appear as inline comments on your pull request, making it easy to identify and fix issues:

![PR comment with violation](https://user-images.githubusercontent.com/6915328/149333188-4600a75d-5670-4013-9395-d5852e3c7839.png)

*[View complete example PR](https://github.com/dbelyaev/action-checkstyle-tester/pull/9) with Checkstyle violations and comments*

## Usage

[Quick Start](#quick-start) relies on the defaults. The workflow below instead posts inline PR review comments, as in the screenshot above, and reports violations as warnings:

```yaml
name: checkstyle
on: [pull_request]
permissions: {}
jobs:
  checkstyle:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
      - uses: dbelyaev/action-checkstyle@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          reporter: github-pr-review
          level: warning
```

### Security Note: Pin by Tag or by Hash?

When using GitHub Actions, you can pin to a specific version in two ways:

#### Pinning by Tag

```yaml
- uses: dbelyaev/action-checkstyle@v4 # pin to the latest major tag
```

```yaml
- uses: dbelyaev/action-checkstyle@v4.7.1 # pin to specific version tag
```

- **Pros**: Convenient, automatically receives updates
- **Cons**: Less secure, as tags can be modified to point to different commits

#### Pinning by Commit SHA

```yaml
- uses: dbelyaev/action-checkstyle@29033e5cb5374c366d720732c5a7ff81203f022d # v4.7.1
```

- **Pros**: Maximum security, guarantees the exact same code runs every time
- **Cons**: Requires manual updates when new versions are released

#### Best Practice

GitHub [officially recommends](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions#using-third-party-actions) pinning actions to a full length commit SHA for production workflows and 3rd party actions to ensure security. For non-critical workflows, major version tags provide a reasonable balance between convenience and safety.

For automated SHA updates, consider using tools like [Dependabot (owned by GitHub)](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/keeping-your-actions-up-to-date-with-dependabot) or [Renovate (owned by mend.io)](https://github.com/apps/renovate) to keep your actions current while maintaining security.

## Required Permissions

This action requires specific GitHub token permissions depending on the reporter you choose. Set these in your workflow's `permissions` block:

| Reporter | Required Permissions |
| --- | --- |
| `github-pr-check` | `checks: write`, `contents: read` |
| `github-check` | `checks: write`, `contents: read` |
| `github-pr-review` | `pull-requests: write`, `contents: read` |

**Example — `github-pr-check` (default reporter):**

```yaml
name: checkstyle
on: [pull_request]
permissions: {}
jobs:
  checkstyle:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      checks: write
    steps:
      - uses: actions/checkout@v7
      - uses: dbelyaev/action-checkstyle@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

**Example — `github-pr-review` reporter:**

```yaml
name: checkstyle
on: [pull_request]
permissions: {}
jobs:
  checkstyle:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
      - uses: dbelyaev/action-checkstyle@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          reporter: github-pr-review
```

> **Best Practice:** Define empty default permissions at the workflow level (`permissions: {}`) and grant only the minimum required permissions per job. See [GitHub's security hardening guide](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions#using-githubs-security-features) for details.

## Input Parameters

Quick reference for all inputs. Click a name to jump to its detailed description.

Checkstyle inputs:

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| [`checkstyle_config`](#checkstyle_config) | No | `google_checks.xml` | Checkstyle ruleset to apply (built-in or custom path). |
| [`checkstyle_version`](#checkstyle_version) | No | Latest | Checkstyle version to use for analysis. |
| [`checkstyle_classpath`](#checkstyle_classpath) | No | `''` | Extra classpath entries for custom checks. |
| [`workdir`](#workdir) | No | `.` | Working directory for analysis, relative to repository root. |
| [`properties_file`](#properties_file) | No | `''` | Path to a properties file defining variables for the config. |
| [`exclude`](#exclude) | No | `''` | Newline-separated directories/files to exclude. |

Reviewdog inputs:

| Name | Required | Default | Description |
| --- | --- | --- | --- |
| [`github_token`](#github_token) | No | `${{ github.token }}` | GitHub token for API authentication. |
| [`reporter`](#reporter) | No | `github-pr-check` | How reviewdog reports violations. |
| [`level`](#level) | No | `info` | Severity level for reported violations. |
| [`filter_mode`](#filter_mode) | No | `added` | Which files/lines reviewdog reports on. |
| [`fail_level`](#fail_level) | No | `none` | When reviewdog fails the workflow. |
| [`reviewdog_flags`](#reviewdog_flags) | No | `''` | Additional flags passed to reviewdog. |

The examples below show only the `with:` block. Place it under the `dbelyaev/action-checkstyle` step shown in [Usage](#usage).

### Checkstyle Parameters

#### `checkstyle_config`

Specifies which Checkstyle ruleset to apply during analysis.

Two built-in configurations are available:

- `google_checks.xml` - [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) rules
- `sun_checks.xml` - [Sun Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) rules

You can also supply a custom Checkstyle configuration file from your repository. Provide the path relative to the repository root. See the [Checkstyle configuration documentation](https://checkstyle.org/config.html) to learn how to create custom rules.

> **Note:** If the specified configuration file is not found or contains invalid XML, the workflow will fail with an error message.

**Default:** `google_checks.xml`

**Example:**

```yaml
with:
  github_token: ${{ secrets.GITHUB_TOKEN }}
  reporter: github-pr-review
  checkstyle_config: sun_checks.xml
```

*[Example PR](https://github.com/dbelyaev/action-checkstyle-tester/pull/10) demonstrating Sun code conventions configuration*

---

#### `checkstyle_version`

Specifies which Checkstyle version to use for analysis.

Browse available versions on the [Checkstyle releases page](https://github.com/checkstyle/checkstyle/releases/).

> **Important:** By default, this action automatically uses the latest Checkstyle version. New Checkstyle releases may introduce:
>
> - New rules that flag previously accepted code
> - Modified rule behavior causing different violation counts
> - Deprecated configuration options
>
> **Recommended:** Pin to a specific version in production workflows to ensure consistent and reproducible builds. Update the version intentionally when you're ready to address any new violations.

**Default:** Latest available version

**Accepted format:** digits and dots only (for example `10.21.0`). Any other non-empty value is rejected before any download, because the value is interpolated into the release download URL. Note that a custom version is fetched at runtime and is *not* checksum-verified — only the version bundled in the image is pinned by sha256.

**Example:**

```yaml
with:
  github_token: ${{ secrets.GITHUB_TOKEN }}
  reporter: github-pr-review
  checkstyle_version: "12.3.0" # use double quotes for version numbers
```

---

#### `checkstyle_classpath`

Extra classpath entries for Checkstyle. Use this when your configuration references custom checks (your own `Check` classes or third-party check libraries) that are not part of the Checkstyle distribution.

Uses Java classpath syntax: colon-separated JAR files or class directories, or `directory/*` for every JAR in a directory. The entries are appended after the bundled Checkstyle JAR. Relative paths resolve from the repository root, not the `workdir` parameter. Build the JAR in an earlier workflow step if it is not committed to the repository.

> **Security:** Classes on this classpath run inside the action with its credentials, and can read the GitHub token from the environment. Treat everything on this classpath as code you are choosing to execute.
>
> - **The risk is untrusted code plus credentials.** It is not tied to one trigger. Never put files that a pull request can change on the classpath of a job that holds secrets or a write-scoped token. Typical examples are `pull_request_target`, `workflow_run`, and `issue_comment`/ChatOps jobs that check out the PR head.
> - **Leaving out `github_token` does not remove the credential:** it defaults to `${{ github.token }}`. Same-repository `pull_request` runs can get a write-scoped token. Fork PRs usually get a read-only token (this is configurable), and even a read-only token can read private repository data. Grant the job only the [permissions it needs](#required-permissions).
> - **Build custom checks from trusted inputs:** use a separate checkout of a trusted ref, with trusted build scripts and dependencies. Building trusted sources with Gradle/Maven configuration from the pull request still runs the pull request's code. Alternatively, download a pinned artifact and verify its checksum against a value from a trusted source, never from the pull request.
> - **Empty entries inside a non-empty value are rejected** (leading, trailing or doubled `:`, for example `:lib/a.jar` or `a.jar::b.jar`), because Java treats them as the working directory, which is the workspace root. A `.` entry adds the workspace root's loose classes and resources. A `*` entry adds every JAR in the workspace root. Avoid both unless you mean it.

**Default:** `''` (empty — no extra entries; only the bundled Checkstyle JAR is used)

**Example:**

```yaml
with:
  github_token: ${{ secrets.GITHUB_TOKEN }}
  reporter: github-pr-review
  checkstyle_config: config/checkstyle.xml
  checkstyle_classpath: build/libs/custom-checks.jar:lib/*
```

---

#### `workdir`

Working directory for Checkstyle analysis, relative to the repository root.

**Default:** `'.'` (root)

---

#### `properties_file`

Path to a properties file (relative to repository root) for defining variables used in your Checkstyle configuration.

Use this to avoid repetition and centralize configuration values. The properties file should use standard [Java properties format](https://docs.oracle.com/javase/tutorial/essential/environment/properties.html) (`key=value`).

> **Note:** If the specified file is not found, the workflow will fail. Referenced properties in the config file must exist in the properties file, or Checkstyle will report an error.

**Default:** `''` (empty)

**Example:**

```yaml
with:
  github_token: ${{ secrets.GITHUB_TOKEN }}
  reporter: github-pr-review
  checkstyle_config: ./properties_file/test_checks.xml
  properties_file: ./properties_file/additional.properties
```

*[Example PR](https://github.com/dbelyaev/action-checkstyle-tester/pull/11) demonstrating properties file usage with custom configuration*

---

#### `exclude`

Newline-separated list of directories or files to exclude from Checkstyle analysis.

Paths are relative to the repository root. Uses Checkstyle's native `-e` flag, so subdirectories of excluded paths are also excluded automatically.

> **Note:** Paths are resolved relative to the repository root, not the `workdir` parameter.

**Default:** `''` (empty — all files are scanned)

**Example (single path):**

```yaml
with:
  github_token: ${{ secrets.GITHUB_TOKEN }}
  reporter: github-pr-review
  exclude: "build/generated"
```

**Example (multiple paths):**

```yaml
with:
  github_token: ${{ secrets.GITHUB_TOKEN }}
  reporter: github-pr-review
  exclude: |
    build/generated
    src/main/java/legacy
    third-party
```

### Reviewdog Parameters

#### `github_token`

GitHub token for API authentication, used by reviewdog to post comments and annotations.

Use `${{ secrets.GITHUB_TOKEN }}` (automatically provided by GitHub Actions) or `${{ github.token }}` in your workflow.

> **Note:** The required permissions depend on the reporter used:
>
> - `github-pr-check` and `github-check` require `checks: write`
> - `github-pr-review` requires `pull-requests: write`
>
> You may need to grant these permissions explicitly in your workflow (recommended), depending on your repository's default `GITHUB_TOKEN` permissions.

**Default:** `${{ github.token }}`

**Example:**

```yaml
with:
  github_token: ${{ secrets.GITHUB_TOKEN }}
```

For more information about GitHub tokens, see the [automatic token authentication documentation](https://docs.github.com/en/actions/security-guides/automatic-token-authentication).

---

#### `reporter`

Determines how reviewdog reports Checkstyle violations in GitHub.

**Values:** `github-pr-check`, `github-check`, `github-pr-review`

See the [reviewdog reporters documentation](https://github.com/reviewdog/reviewdog#reporters) for detailed examples, screenshots, and permission requirements for each reporter type.

**Default:** `github-pr-check`

---

#### `level`

Sets the severity level for reported violations, affecting GitHub status check results.

**Values:** `info`, `warning`, `error`

> Any other non-empty value fails the step with an error naming the offending value; an empty value falls back to the default.

Control GitHub status check behavior:

| Level     | GitHub Status |
| --------- | ------------- |
| `info`    | neutral       |
| `warning` | neutral       |
| `error`   | failure       |

**Default:** `info`

---

#### `filter_mode`

Filtering mode for the reviewdog command.

**Values:** `added`, `diff_context`, `file`, `nofilter`

> Any other non-empty value fails the step with an error naming the offending value; an empty value falls back to the default.

See the [reviewdog filter-mode documentation](https://github.com/reviewdog/reviewdog#filter-mode) for detailed explanations of when to use each filtering mode.

**Default:** `added`

---

#### `fail_level`

Determines when reviewdog exits with a non-zero code, failing the workflow.

**Values:** `none`, `any`, `info`, `warning`, `error`

> Any other non-empty value fails the step with an error naming the offending value; an empty value falls back to the default.

By default (`none`), reviewdog exits with code `0` even when violations exist. Set this to fail your workflow when violations at or above the specified severity level are found.

**Default:** `none`

---

#### `reviewdog_flags`

Additional flags appended to the reviewdog command line, for options that have no dedicated input. See the [reviewdog documentation](https://github.com/reviewdog/reviewdog) for the available flags.

Separate several flags with spaces. The value is split on whitespace only: quotes are not interpreted and wildcards (`*`, `?`) are not expanded, so a flag value cannot contain spaces.

> **Note:** These flags come after the ones the action sets from `reporter`, `level`, `filter_mode` and `fail_level`, so repeating one of those flags here overrides the input. Prefer the dedicated inputs.

**Default:** `''`

**Example:**

```yaml
with:
  github_token: ${{ secrets.GITHUB_TOKEN }}
  reviewdog_flags: -tee # also print the raw Checkstyle report to the job log
```

## Contributing

Contributions are welcome! Please see our [Contributing Guide](CONTRIBUTING.md) for details on how to:

- Report bugs and request features
- Submit pull requests
- Follow our code of conduct

We follow the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).

[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](CODE_OF_CONDUCT.md)
[![reviewdog](https://github.com/dbelyaev/action-checkstyle/workflows/reviewdog/badge.svg)](https://github.com/dbelyaev/action-checkstyle/actions?query=workflow%3Areviewdog)
[![release](https://github.com/dbelyaev/action-checkstyle/workflows/release/badge.svg)](https://github.com/dbelyaev/action-checkstyle/actions?query=workflow%3Arelease)
[![depup](https://github.com/dbelyaev/action-checkstyle/workflows/depup/badge.svg)](https://github.com/dbelyaev/action-checkstyle/actions?query=workflow%3Adepup)
[![action-bumpr supported](https://img.shields.io/badge/bumpr-supported-ff69b4?logo=github&link=https://github.com/haya14busa/action-bumpr)](https://github.com/haya14busa/action-bumpr)

## Support

For bugs and feature requests, please [open an issue](https://github.com/dbelyaev/action-checkstyle/issues).

For other questions, contact the maintainer at <action-checkstyle@16bit.no>.

To report a security vulnerability, see the [Security Policy](SECURITY.md).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fdbelyaev%2Faction-checkstyle.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fdbelyaev%2Faction-checkstyle?ref=badge_large)
