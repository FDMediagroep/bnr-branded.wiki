## Add external collaborators

Add external collaborators [here](https://github.com/FDMediagroep/bnr-branded/settings/access)

## Dependabot alerts

Go to the [Security](https://github.com/FDMediagroep/bnr-branded/security) tab and enable [Dependabot alerts](https://github.com/FDMediagroep/bnr-branded/security/dependabot). This will allow dependabot to send an alert when a security vulnerability has been detected.


## CodeQL

Go to the [Security](https://github.com/FDMediagroep/bnr-branded/security) tab and setup Code Scanning Alerts. Completing this step will add a [`codeql-analysis.yml`](https://github.com/FDMediagroep/bnr-branded/blob/main/.github/workflows/codeql-analysis.yml) file in the [`/.github/workflows`](https://github.com/FDMediagroep/bnr-branded/tree/main/.github/workflows) folder.

## Automate Builds + Tests

Add a [`/.github/workflows/build.yml`](https://github.com/FDMediagroep/bnr-branded/blob/main/.github/workflows/build.yml) to use GitHub Actions to automate builds/tests of the project

## Add environment variables

Add `new repository secrets` for use during builds/tests [here](https://github.com/FDMediagroep/bnr-branded/settings/secrets/actions).