# ANDRICK IA MÁSTER CONTROL: Copilot and signature traceability

## Scope

This project profile adds repository-specific Copilot guidance and a read-only GitHub Actions check. It does not modify application source, the existing license or terms, or configure Copilot's underlying model. The JSON file is descriptive metadata; Copilot does not automatically load it. `.github/copilot-instructions.md` is the supported repository custom-instructions file.

The project attribution in the profile reflects the attribution requested for this repository. It does not independently verify legal ownership or alter the existing license. No credentials or private address are stored here.

## Signature check

`.github/workflows/validate-signed-commits.yml` runs for pull request updates and pushes to `main`. For a pull request, it checks each commit listed by GitHub; for a push, it checks the event's head commit. It reads GitHub's commit verification result using a read-only workflow token and writes a table to that run's summary. Unverified commits fail the check. The workflow does not write to the repository or publish an append-only log file.

A GitHub-verified signature is evidence that GitHub verified the commit signature according to its supported verification process. It is not proof of a person's legal identity, that two accounts belong to the same person, biometric authentication, or ownership of rights. Branch protection is separate: a repository administrator must enable the signed-commit requirement and require this check if it should block merges. This session could not inspect `main` branch protection.

## Copilot profile

The Centinela, Escudero, and IA Support names are guidance labels, not authentication mechanisms or security controls. The instructions tell Copilot to preserve the existing license and terms, distinguish evidence from claims, protect private data, and report limitations. They do not train a model or grant Copilot extra authority.

## Limitations and review

Copilot Automations are unavailable for this public repository in the current repository configuration. This implementation uses GitHub Actions instead. Review the Actions summary for each run; no credentials, address, email, or author names are included in the report. The check validates only the commits selected by its triggering event and must be required through repository settings to act as a merge gate.
