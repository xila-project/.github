# Security policy

This policy applies to each `xila-project` repository that has no security policy of its own.

## Report a vulnerability

Report a vulnerability through a private channel. Do not report it in a public issue, a pull request, a discussion or the Matrix room.

1. **GitHub private vulnerability reporting.** Open the **Security** tab of the affected repository and select **Report a vulnerability**.
2. **Email.** Send the report to [contact@xila.dev](mailto:contact@xila.dev).

## What to include

- The affected repository, and the commit, release or package version.
- The target: the board and release file, the native runtime or the browser runtime.
- The Cargo features and the configuration that the problem needs.
- The steps that reproduce the problem, or a proof of concept.
- The access that an attacker needs, and what the attacker gets.
- Whether the problem is already public, and who else knows about it.

Remove passwords, private keys, network names and personal data from logs before you send them.

## Response times

- We confirm each report within 7 days.
- We tell you within 14 days if we can reproduce the problem and how serious it is.
- We fix serious problems first, but we do not promise a date for a fix.
- We agree the date of publication with you, at the latest 90 days after your report.

These times are targets, not a contract.

## Supported versions

Xila is before version 1.0. It has no stable release.

| Version                                                                                           | Security fixes |
| ------------------------------------------------------------------------------------------------- | -------------- |
| The `main` branch of each repository that is not archived                                         | Yes            |
| The [newest development release](https://github.com/xila-project/platforms/releases) of Platforms | Yes            |
| Older development releases                                                                        | No             |

A published release does not change. A fix goes to `main` first. A fix for a board image reaches you only in a newer development release. Application packages and the package tools have their own releases. A fix for them reaches you only in a newer release.

## Security properties and limits

The [security page](https://www.xila.dev/explanation/security/) of the documentation says what Xila verifies, what a device maker must configure and what Xila does not protect.
