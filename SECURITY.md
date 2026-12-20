# Security policy

## Supported versions

Only the latest version on the `main` branch is supported.

## Reporting a vulnerability

Please do not report security issues in a public issue.

Use GitHub's private reporting: go to the **Security** tab of this repository and choose **Report a vulnerability**. If that option is not available, open an issue asking for a private way to get in touch, without describing the vulnerability.

Please include the steps to reproduce the problem, the browser you used and what you think the impact is. Do not include real personal documents in your report.

This is a volunteer-run project. Reports are handled on a best-effort basis, with no guaranteed response time.

## What is in scope

- Any behavior that sends a user's file or its content off their device
- Cross-site scripting or other code injection in the page
- Problems with the third-party scripts loaded by the page, such as a compromised or unpinned dependency

## What is out of scope

- Removal of the watermark. A visible watermark deters casual reuse but cannot stop a determined person. This is described in the README.
- Vulnerabilities in the browser, in the hosting platform or in third-party services themselves
