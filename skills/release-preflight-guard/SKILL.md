---
name: release-preflight-guard
description: >
  Pre-release security, privacy, compliance, and honest-verification gate before
  tagging, packaging installers, or publishing a GitHub Release. Use before any
  public release or version bump to audit secrets, CI status, SHA-256 checksums,
  unsigned-binary guidance, third-party licenses, and real-machine smoke tests.
---

# Release Preflight Guard (发版防呆与安全收口门禁)

## Purpose
Ensure every public release is secure, reproducible, legally/ethically transparent, and completely honest about what has and has not been verified on real hardware.

## When to Trigger
- Before cutting a version tag (e.g., `vX.Y.Z`), building an installer/binary, or publishing a GitHub Release.
- After final release-branch merges to verify README, privacy claims, CI workflows, and artifacts match reality.

---

## Mandatory Preflight Checklist

### Gate 1: Secrets, Credentials & Privacy Boundary (密钥与隐私边界)
- [ ] **Secret Scan Clean**: Run automated secret scanning (e.g., `gitleaks`) with `0` findings across current tree and release commits.
- [ ] **Zero Plaintext Credential Persistence**: Confirm API keys/tokens (e.g., optional cloud STT/LLM keys) are never hardcoded, committed in sample configs, logged in plaintext, or written insecurely to disk.
- [ ] **Truthful Privacy Statement**: README / release notes accurately separate:
  - What runs **100% locally offline** by default.
  - What **optional features** contact external networks, what data is sent, and how they are disabled by default.

### Gate 2: Version Consistency, CI & Artifact Integrity (版本、CI 与产物校验)
- [ ] **Version Alignment**: Version string matches across package metadata (`pyproject.toml` / `__version__`), changelog, installer script, and target git tag.
- [ ] **CI All Green**: Every required CI workflow is passing on the exact release commit (unit tests, cross-platform/OS-specific tests, secret scan, packaging/installer build). Never release over a red or stale run.
- [ ] **Checksums Published**: Generate `SHA-256` hashes for every release binary/installer (e.g., `SHA256SUMS.txt` or release notes table) and include a one-line verification command for users (e.g., PowerShell `Get-FileHash <file> -Algorithm SHA256`).

### Gate 3: Packaging, Unsigned Binary UX & License Compliance (安装包与协议合规)
- [ ] **Unsigned Binary / SmartScreen Notice**: If Windows/macOS binaries are not code-signed, document the expected OS warning (e.g., Windows Defender SmartScreen) transparently in README / Release Notes along with how to verify the SHA-256 hash or build from source.
- [ ] **Third-Party & Model Weight Compliance**: Audit bundled dependencies, runtimes, and pretrained model weights (e.g., ONNX, VAD, ASR, OCR models) for:
  - License compatibility with the project's own license.
  - Required attributions / `THIRD_PARTY_NOTICES` or license links.
  - Clear distinction between code bundled in the repo vs. weights downloaded at runtime.

### Gate 4: Honest Real-Machine Verification Boundary (诚实的真机验证边界)
- [ ] **Separate CI vs. Real-Machine Claims**: Never present unit tests or mocked CI runs as proof of physical hardware/OS behavior.
- [ ] **Real-Machine Smoke Test Matrix**: Define and track hardware/environment flows that require a real target machine (examples for desktop apps):
  1. Clean install & overwrite/upgrade install first-launch check.
  2. Real hardware I/O edge cases (e.g., low microphone gain/volume, device hot-plug, DPI scaling).
  3. Optional online/cloud feature toggle, error handling, and clean fallback to offline mode.
  4. Uninstall / cleanup behavior and residual config/log check.
- [ ] **Draft / Pre-Release Discipline**: If any real-machine smoke test is pending, mark the release as Draft or explicitly disclose the verification boundary in Release Notes until completed.

---

## Output Format: Release Preflight Report

Always conclude the audit with the following structured verdict:

```markdown
## Release Preflight Report — <version> (<commit>)

### Gate Summary
- Gate 1 (Secrets & Privacy): PASS / FAIL
- Gate 2 (Version, CI & SHA-256): PASS / FAIL
- Gate 3 (Packaging & Licenses): PASS / FAIL
- Gate 4 (Real-Machine Verification): PASS / PARTIAL (Pending Smoke Tests) / FAIL

### Blockers (Must Fix Before Publish)
- <None, or numbered concrete blockers>

### Pending Real-Machine Smoke Tests
- [ ] <item 1>
- [ ] <item 2>

### User Verification Snippet (SHA-256)
PowerShell:
`Get-FileHash .\<artifact-name> -Algorithm SHA256`

### Final Verdict
`RELEASE: GO` | `RELEASE: GO (DRAFT / PENDING SMOKE TESTS)` | `RELEASE: NO-GO`
```

## Hard Stop Conditions (`RELEASE: NO-GO`)
Block release immediately if:
- Any secret scan alert or plaintext credential leak exists.
- Any required CI job (including target OS tests or installer build) is failing or skipped on the release commit.
- README / Release Notes make unverified claims about privacy, offline execution, or real-machine testing.
