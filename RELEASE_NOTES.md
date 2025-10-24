# Bauform Release Notes

## 2025-10-24 — r0.1 Initial Public Beta

- **Paper:** Initial publication with 5 production-ready tools validated
- **Artifacts:** Signed bundles with Ed25519 cryptographic verification
- **Beta Engine API:** Public endpoint with rate limiting (3 req/min anonymous, 30 req/min authenticated)
- **Quotas:** 10 MB payload limit, 30s timeout per request
- **Security:** SSRF protection, PII ban, structured logging
- **Verification:** Public key and verification scripts in bauform-evals repo

### Links
- **Paper:** https://github.com/gavinedwards/bauform-paper
- **Artifacts:** https://github.com/gavinedwards/bauform-evals
- **Beta API:** https://bauform-beta.fly.dev

### Tools Validated
1. CSV Email Validator
2. CSV Column Analyzer
3. JSON Validator
4. Text Word Counter
5. Date Parser

All tools achieved **PRODUCTION-READY** status with 100% success rate across functional, security, performance, and stability gates.

