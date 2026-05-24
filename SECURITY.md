# Security Policy

## Absolute Zero-Knowledge Mandate

Lorein.org operates on public and uncostly infrastructure. Therefore, no operational secret, private cryptographic key, or infrastructure credential shall ever be stored in plaintext.

```mermaid
graph LR
    Secret[Raw Secret] --> SOPS[Mozilla SOPS / Age]
    SOPS --> Encrypted[Chiphertext Git-Safe]
```

## Vulnerability Reporting

Do not open public issues for security vulnerabilities. Submit encrypted
reports using the security coordinator's public GPG key available in the
`lorein-governance-hub` master identity file.
