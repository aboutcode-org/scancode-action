# ScanCode.io Azure Pipeline Template

Run [ScanCode.io](https://github.com/aboutcode-org/scancode.io) pipelines from your Azure DevOps Pipelines.

- [Usage](#usage)
  - [Basic](#basic)
  - [Parameters](#parameters)
- [Examples](#examples)
  - [Scan repo codebase](#scan-repo-codebase)
  - [Run a specific pipeline](#run-a-specific-pipeline)
  - [Run multiple pipelines](#run-multiple-pipelines)
  - [Choose the output formats](#choose-the-output-formats)
  - [Provide download URLs inputs](#provide-download-urls-inputs)
  - [Check for compliance issues](#check-for-compliance-issues)
  - [Define a custom project name](#define-a-custom-project-name)
  - [Use a specific ScanCode.io Docker image](#use-a-specific-scancodeio-docker-image)
- [Where are the scan results?](#where-are-the-scan-results)

## Usage

The template runs ScanCode.io from its pre-built Docker image, on a Microsoft-hosted
Ubuntu agent, where Docker and PostgreSQL are available.

### Basic

Reference this repository as a resource, through a GitHub service connection, and use
the template in your pipeline steps:

```yaml
resources:
  repositories:
    - repository: scancode-action
      type: github
      name: aboutcode-org/scancode-action
      ref: refs/tags/v1
      endpoint: github-service-connection  # Name of your GitHub service connection

pool:
  vmImage: ubuntu-latest

steps:
  - template: azure-pipelines/scancode-template.yml@scancode-action
    parameters:
      pipelines: "scan_codebase"
      outputFormats: "json xlsx spdx cyclonedx"
```

The `refs/tags/v1` ref runs the latest `v1.x.y` release, see
[Versions](../README.md#versions). See the [example pipeline](examples/scan-codebase.yml).

### Parameters

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    # Names of the pipelines (comma-separated) and in order.
    # Default is 'scan_codebase'
    pipelines:

    # The list of output formats to generate.
    # Default is 'json xlsx spdx cyclonedx'
    outputFormats:

    # Path of the pipeline inputs, within $(Pipeline.Workspace).
    # Default is '$(Build.SourcesDirectory)/scancode-inputs'
    inputsPath:

    # Provide one or more URLs to download for the pipeline run execution.
    inputUrls:

    # Name of the project.
    # Default is 'scancode-devops'
    projectName:

    # Name of the outputs archive.
    # Default is 'scancode-outputs'
    outputsArchiveName:

    # Check for compliance issues in the project.
    # Exits with a non-zero status if compliance issues are detected.
    # Default is false
    checkCompliance:

    # Failure level for compliance check. Options: ERROR, WARNING, MISSING.
    # Default is 'ERROR'
    complianceFailLevel:

    # Exit with a non-zero status if known vulnerabilities are detected in discovered
    # packages and dependencies.
    # Default is false
    complianceFailOnVulnerabilities:

    # Check for known vulnerabilities in the discovered packages and dependencies.
    # Exits with a non-zero status if a vulnerability matches all the provided
    # vulnerabilities* criteria, any vulnerability without criteria.
    # Requires the find_vulnerabilities pipeline, after the ones finding the packages.
    # Default is false
    checkVulnerabilities:

    # Fail only on a risk score of at least this value, from 0 to 10.
    vulnerabilitiesMinRiskScore:

    # Fail only on an exploitability of at least this value, from 0 to 2.
    vulnerabilitiesMinExploitability:

    # Fail only on a weighted severity of at least this value, from 0 to 10.
    vulnerabilitiesMinWeightedSeverity:

    # Fail only on an SSVC decision of at least this priority.
    # Options: Track, Track*, Attend, Act.
    vulnerabilitiesMinSsvcDecision:

    # Do not fail on the vulnerabilities without a fixed version available.
    # Default is false
    vulnerabilitiesOnlyFixed:

    # Do not fail on the vulnerabilities without a value for one of the provided
    # vulnerabilitiesMin* criteria.
    # Default is false
    vulnerabilitiesIgnoreUnscored:

    # Do not fail on the packages of these PURL types (space-separated).
    vulnerabilitiesExcludePackageTypes:

    # ScanCode.io Docker image to use.
    # Default is the full image of a pinned ScanCode.io release
    scancodeioImage:

    # Environment variables provided to ScanCode.io: VULNERABLECODE_URL,
    # VULNERABLECODE_API_KEY, VULNERABLECODE_USER, VULNERABLECODE_PASSWORD,
    # and the FEDERATEDCODE_GIT_* settings. Other variables are not provided.
    # Default is empty
    env:
```

The `pythonVersion` and `scancodeioRepoBranch` parameters are still accepted, but not
used since the template runs the ScanCode.io Docker image. A warning is shown when
`scancodeioRepoBranch` is provided: use `scancodeioImage` instead.

## Examples

### Scan repo codebase

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    inputsPath: "$(Build.SourcesDirectory)"
```

### Run a specific pipeline

[Built-in pipelines list](https://scancodeio.readthedocs.io/en/latest/built-in-pipelines.html)

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    pipelines: "analyze_docker_image"
    inputUrls: "docker://alpine:3.24.4"
```

### Run multiple pipelines

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    pipelines: "scan_codebase,find_vulnerabilities"
    env:
      VULNERABLECODE_URL: https://public.vulnerablecode.io/
```

#### Configure the `find_vulnerabilities` pipeline

The `find_vulnerabilities` pipeline requires access to a VulnerableCode instance,
which can be defined using the `VULNERABLECODE_URL` environment variable.
If the instance requires an API key, provide it from a secret variable with the
`VULNERABLECODE_API_KEY` environment variable:

```yaml
    env:
      VULNERABLECODE_URL: https://public.vulnerablecode.io/
      VULNERABLECODE_API_KEY: $(VULNERABLECODE_API_KEY)
```

In the example provided, a public instance is referenced.
However, you also have the option to run your own VulnerableCode instance.
For details on setting up and configuring your own instance, please refer to the
[VulnerableCode documentation](https://vulnerablecode.readthedocs.io/en/latest/index.html).

#### Fail on known vulnerabilities

Enable `checkVulnerabilities` to fail the pipeline on the known vulnerabilities of the
discovered packages and dependencies. By default, any vulnerability fails the pipeline.
Use the `vulnerabilities*` parameters to fail only on the ones that matter to you, see
[Fail on known vulnerabilities](../README.md#fail-on-known-vulnerabilities).
For example, to fail when an exploit is published or known, and a fix is available:

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    pipelines: "scan_codebase,find_vulnerabilities"
    checkVulnerabilities: true
    vulnerabilitiesMinExploitability: "1"
    vulnerabilitiesOnlyFixed: true
    env:
      VULNERABLECODE_URL: https://public.vulnerablecode.io/
```

The `complianceFailOnVulnerabilities` parameter of `checkCompliance` remains available,
to fail on any vulnerability.

### Choose the output formats

The supported formats are `json`, `csv`, `xlsx`, `attribution` (HTML notice),
`spdx`, `cyclonedx`, and `ort-package-list`.

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    outputFormats: "json xlsx spdx cyclonedx"
```

> [!NOTE]
> To specify a CycloneDX spec version (default to latest), use the syntax
> `cyclonedx:VERSION` as format value. For example: `cyclonedx:1.5`.

### Provide download URLs inputs

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    pipelines: "map_deploy_to_develop"
    inputUrls: "https://domain.url/source.zip#from https://domain.url/binaries.zip#to"
```

The supported URL schemes are `http://`, `https://`, `docker://`, and `pkg:`
(Package URL). Other URLs are skipped.

### Check for compliance issues

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    checkCompliance: true
    complianceFailLevel: "WARNING"
```

The license policies are read from a `policies.yml` file at the root of the
`inputsPath` directory.
See the [ScanCode.io Policies documentation](https://scancodeio.readthedocs.io/en/latest/policies.html)
for the file format.

> [!IMPORTANT]
> Without a `policies.yml` file, there is nothing to check and the pipeline succeeds.
> With an invalid one, the pipeline fails.

The `complianceFailLevel` sets the compliance alerts that fail the pipeline:

- `ERROR`: `error` alerts.
- `WARNING`: `error` and `warning` alerts.
- `MISSING`: `error` and `warning` alerts, and licenses missing from the policies.

### Define a custom project name

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    projectName: "my-project-name"
```

### Use a specific ScanCode.io Docker image

By default, the template uses the full image of a pinned ScanCode.io release, but you
can point it to another image or tag, for example to always run the latest release:

```yaml
- template: azure-pipelines/scancode-template.yml@scancode-action
  parameters:
    scancodeioImage: "ghcr.io/aboutcode-org/scancode.io:latest-full"
```

## Where are the scan results?

Upon completion of the pipeline, you can **find the scan results** in the
**Artifacts** of the pipeline run summary page.
Look for an artifact named `scancode-outputs`, or your custom `outputsArchiveName`.
This artifact contains the outputs generated in the formats you specified.
