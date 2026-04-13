# Distroless Images Starter Pack

Production-ready starter repository for building, testing, signing, and publishing hardened container images for:

- Go
- Node.js
- Python
- Java
- Rust
- .NET

This repository is designed for GitHub publishing and for alignment with widely used secure software and container security guidance, including:

- NIST SP 800-218 Secure Software Development Framework (SSDF)
- NIST SP 800-190 Application Container Security Guide
- OWASP Docker Security Cheat Sheet
- CIS Docker Benchmark

## What this repo gives you

- Multi-stage Dockerfiles
- Non-root runtime images where practical
- GitHub Actions CI
- GitHub Container Registry publishing workflow
- SBOM and provenance generation
- CodeQL workflow
- Cosign signing workflow
- Compliance mapping notes for SOC 2, PCI DSS, HIPAA, and NIST-style environments
