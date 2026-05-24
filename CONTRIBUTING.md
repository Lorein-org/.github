# Contributing to Lorein.org

Thank you for participating in the Lorein ecosystem. All contributors must
adhere to industrial engineering standards.

## Cryptographic Requirements

Every commit submitted to any repository under this organization must be cryptographically signed using a verified GPG or SSH key. Unsigned contributions will be rejected automatically by enforcement policies.

## Development Workflow

```mermaid
sequenceDiagram
    participant Contributor
    participant LocalBranch as Local Branch
    participant RemoteRepo as Remote Repository
    participant PullRequest as Pull Request
    participant Automation
    participant Maintainer

    Contributor->>LocalBranch: git commit -S -m "Signed commit"
    Note over LocalBranch: Commit signed with GPG key

    Contributor->>RemoteRepo: git push origin feature-branch
    Note over RemoteRepo: Push to remote feature branch

    Contributor->>PullRequest: Open Pull Request (PR)
    Note over PullRequest: GitHub/GitLab UI or CLI

    Automation->>PullRequest: Run CI/CD (Lint, Audit, Tests)
    Note over Automation: Checks pass only if all commits are valid

    Maintainer->>PullRequest: Review & Approve PR
    Note over Maintainer: At least one approval required

    Maintainer->>PullRequest: Merge into Main (Signed Merge Commit)
    Note over PullRequest: Merge commit can also be signed with -S   
```

## Code and Documentation Style

- **Line Length:** Wrap all markdown text lines at 80 characters.
- **Commit Messages:** Follow Conventional Commits format specification.
