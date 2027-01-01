# CI audit — modern-retro-cyber

Last detected failure: Security Audit: .../keccak@3.0.4/node_modules/keccak install$ node-gyp-build || exit 0

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (TypeScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
