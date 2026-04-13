# Security Policy

## Supported images

The images in this repository are maintained on a best-effort basis.
Security maintenance includes:

- dependency updates
- base image refreshes
- rebuilds after critical CVEs
- CI improvements for supply-chain integrity

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub Security Advisories or your preferred private channel.

Include:
- affected image name and tag
- digest if known
- reproduction details
- scanner output if available

## Secure publishing features

This repository is designed to support:

- SBOM generation
- provenance attestations
- GitHub artifact attestations
- optional Cosign image signing
- CodeQL analysis

## What this repository does not guarantee

Using these images does not by itself make a deployment compliant with:

- SOC 2
- PCI DSS
- HIPAA
- FedRAMP
- NIST 800-53

Those outcomes require environment, process, and organizational controls in addition to image hardening.
