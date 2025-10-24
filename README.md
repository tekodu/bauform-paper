# Bauform: Production-Grade Code Generation with Cryptographic Verification

**Gavin Edwards**  
Bauform Software  
gavinedwards@bauformsoftware.com  
https://bauformsoftware.com  
https://x.com/edwgavin

**October 24, 2025**  
**Artifact schema:** `bauform-evals/v1`

---

## Intellectual Property Notice

**This paper describes a methodology for production-grade code generation with cryptographic verification. Generation engine implementation, orchestration logic, and validation mechanisms constitute proprietary intellectual property and are omitted from this publication. All released outputs, including signed results and verification scripts, are sufficient for independent scientific review but do not enable reproduction of the proprietary engine.**

**For commercial licensing or academic collaboration inquiries, contact the author.**

---

## Abstract

We present Bauform, a production-grade code generation system that generates, deploys, and validates working software tools with cryptographic verification. Unlike traditional code generation systems that optimize for benchmark performance, Bauform prioritizes real-world deployability through systematic validation against functional, security, performance, and stability gates. We introduce a multi-model orchestration approach (internals proprietary) that routes generation requests between foundation models based on task characteristics. Our evaluation demonstrates 100% success rate (5/5 tools) passing rigorous production gates, with all artifacts cryptographically signed using Ed25519 for independent verification. This work represents a shift from theoretical code generation capabilities to verifiable, deployable systems that practitioners can immediately use.

**Keywords:** code generation, LLM systems, production deployment, cryptographic verification, software validation

---

## 1. Introduction

### 1.1 Motivation

The landscape of AI-powered code generation has evolved rapidly, with systems like GitHub Copilot, GPT-4, and Claude demonstrating impressive capabilities on coding benchmarks. However, a critical gap exists between generating syntactically correct code and producing **production-ready systems** that can be immediately deployed and used by practitioners.

This gap manifests in several dimensions:

1. **Security**: Generated code often lacks input validation, error handling, and protection against common vulnerabilities
2. **Deployability**: Code that works in isolation frequently fails when integrated into real deployment environments
3. **Verification**: No standardized method exists for independently verifying that generated tools meet claimed specifications
4. **Consistency**: Single-model systems show high variance in output quality across different task types

### 1.2 Contributions

We address these challenges with Bauform, a complete system for production-grade code generation that makes the following contributions:

1. **Multi-Model Orchestration**: A proprietary routing mechanism that selects between foundation models based on task characteristics; routing logs retained for audit

2. **Automated Validation Pipeline**: Complete end-to-end testing with four hard gates (functional, security, performance, stability) that all generated tools must pass

3. **Cryptographic Verification**: Ed25519 signatures on all results enabling independent verification of claims without requiring trust in the generator

4. **Reproducible Evaluation**: Open artifacts with complete test results, enabling scientific review while protecting proprietary methods

### 1.3 Design Philosophy

Bauform is built on three core principles:

**Production Over Performance**: We optimize for code that deploys successfully and handles real-world edge cases, rather than maximizing scores on synthetic benchmarks.

**Verification Over Trust**: Every generated tool includes cryptographic signatures and complete test artifacts, enabling independent verification without requiring trust in the generator.

**Practical Over Theoretical**: The system focuses on immediately useful tools (data validators, text processors, file converters) rather than demonstrating capabilities on abstract problems.

---

## 2. System Architecture

### 2.1 Overview

Bauform consists of four primary components that work together to generate, deploy, test, and verify production-ready tools:

```
┌─────────────────────────────────────────────────────────────┐
│                  Generation Engine                          │
│  - Multi-model orchestration (proprietary)                  │
│  - Security requirements enforced by validation gates       │
│  - Iterative build-and-validate loop                        │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                 Deployment Pipeline                         │
│  - Automated containerization                               │
│  - Cloud deployment with health checks                      │
│  - Public URL generation                                    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                 Validation Harness                          │
│  - Functional tests (correct outputs)                       │
│  - Security tests (input validation, limits)                │
│  - Performance tests (latency, resource usage)              │
│  - Stability tests (edge cases, error handling)             │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│              Cryptographic Signing                          │
│  - Ed25519 keypair                                          │
│  - Signed result bundles                                    │
│  - Public verification scripts                              │
└─────────────────────────────────────────────────────────────┘
```

**Note:** Internal implementation details for each component are proprietary. This paper describes the architectural approach and provides verifiable results.

### 2.2 Multi-Model Orchestration

We route generation requests between foundation models based on task characteristics. Routing by task characteristics produced production-ready outputs across all evaluated tools. Routing logs are retained for audit. Comparative baselines are out of scope for this paper.

**Design constraints:**
- **Transparency**: All routing decisions are logged for auditing
- **Cost Awareness**: Routing considers both quality and API cost

**Implementation specifics are proprietary.**

### 2.3 Security Requirements

Security requirements are enforced by automated validation gates applied to every generated tool. The generator may vary; the gates are invariant and define the publish/no-publish boundary.

**Core security requirements (validated by security gates):**

1. **Input Validation**
   - File path validation and canonicalization
   - File extension whitelisting
   - Size limits per tool (5-10MB typical)
   - Row/record limits per tool (≤100k rows typical)

2. **Path Traversal Protection**
   - Canonical path resolution
   - Restricted file system access
   - No arbitrary path acceptance

3. **Resource Limits**
   - Per-tool file size caps (see Appendix A)
   - Maximum iteration counts
   - Timeout protection

4. **Error Handling**
   - Generic error messages (no stack trace exposure)
   - Detailed logging for debugging
   - Graceful degradation

5. **Data Sanitization**
   - Input escaping in outputs
   - Format validation (emails, URLs, dates)
   - CSV injection prevention

All generated tools are validated against these requirements through automated security gates (Section 3).

---

## 3. Validation Methodology

### 3.1 Production Gates

Every generated tool must pass four **hard gates** to be marked as production-ready:

#### Gate 1: Functional
- Tool processes valid inputs correctly
- Outputs match expected format and content
- Core functionality works as specified
- **Pass Criteria:** 100% of test cases succeed

#### Gate 2: Security
- Input validation present for all external data
- File size and row limits enforced per tool specification
- Path traversal protection implemented
- Error messages don't expose internals
- **Pass Criteria:** All security requirements verified

#### Gate 3: Performance
- Response latency under 3 seconds for standard inputs
- Proper resource management (no memory leaks)
- Handles appropriately-sized files efficiently
- **Pass Criteria:** Latency and resource metrics within bounds

#### Gate 4: Stability
- Handles edge cases gracefully (empty files, malformed data)
- Provides meaningful error messages
- Recovers from failures appropriately
- **Pass Criteria:** All edge case tests pass

**A tool must pass ALL four gates** to receive a production-ready verdict.

### 3.2 Test Execution

Tests are executed automatically against deployed tools using standard HTTP requests. This ensures we're validating the complete deployed system, not just generated code in isolation.

**Test execution details:**
- Deployed to production cloud environment
- Accessed via public HTTPS URLs
- Tested with real file uploads and edge cases
- Results cryptographically signed with Ed25519

### 3.3 Cryptographic Signing

Every test result is signed using Ed25519 with canonical JSON formatting to enable independent verification. Verification uses canonical compact JSON with sorted keys; all bundles use SHA-256 for content hashes. See artifact repo for `verify_bundle.py`.

**Canonical bundle format:**

```python
import json
from nacl.signing import SigningKey, VerifyKey
from nacl.encoding import HexEncoder

def canonical(obj) -> bytes:
    """Canonical JSON: compact, sorted keys."""
    return json.dumps(obj, separators=(",", ":"), sort_keys=True).encode("utf-8")

# Signing (performed by Bauform)
signing_key = SigningKey(bytes.fromhex("<private_key_hex>"))
payload = {...}  # dict with test results
payload_bytes = canonical(payload)
sig = signing_key.sign(payload_bytes).signature.hex()
bundle = {"payload": payload, "sig": f"ed25519:{sig}"}

# Verification (anyone can perform)
pub_hex = "9c6ac19b20b1015a23f52344971d570a2a3d904fef51056f91a4c4d2191a05b1"
verify_key = VerifyKey(pub_hex, encoder=HexEncoder)
verify_key.verify(
    canonical(bundle["payload"]), 
    bytes.fromhex(bundle["sig"].split(":")[-1])
)
```

**Public Key:** `9c6ac19b20b1015a23f52344971d570a2a3d904fef51056f91a4c4d2191a05b1`

All signatures and verification scripts are available at: https://github.com/tekodu/bauform-evals

---

## 4. Evaluation

### 4.1 Test Domains

We evaluate Bauform across five representative domains common in data engineering and software consulting:

| Domain | Tool | Specification Summary |
|--------|------|----------------------|
| Data Validation | CSV Email Validator | Validate email addresses in CSV files, return validation report |
| Data Analysis | CSV Column Analyzer | Analyze CSV columns: unique values, types, distributions |
| Data Validation | JSON Validator | Validate JSON syntax and structure, output report |
| Text Processing | Text Word Counter | Count total/unique words, show frequency distribution |
| Date Processing | Date Parser | Extract and normalize dates to ISO 8601 |

Each specification includes:
- Core functionality requirements
- Security constraints (file size limits, input validation)
- Output format requirements
- Deployment constraints (in-memory processing)

Complete specifications are provided in Appendix A.

### 4.2 Results

All five tools successfully passed production-ready validation:

| Tool | Functional | Security | Performance | Stability | Verdict |
|------|------------|----------|-------------|-----------|---------|
| CSV Email Validator | PASS | PASS | PASS | PASS | **PRODUCTION-READY** |
| CSV Column Analyzer | PASS | PASS | PASS | PASS | **PRODUCTION-READY** |
| JSON Validator | PASS | PASS | PASS | PASS | **PRODUCTION-READY** |
| Text Word Counter | PASS | PASS | PASS | PASS | **PRODUCTION-READY** |
| Date Parser | PASS | PASS | PASS | PASS | **PRODUCTION-READY** |

**Success Rate:** 5/5 (100%)

### 4.3 Performance Metrics

**Response Latency** (HTTP round-trip for deployed tools, computed from single sample per tool; distribution not reported):

| Tool | Latency (ms) | Tool ID | Public URL |
|------|-------------|---------|------------|
| CSV Email Validator | 2000 | `94b9e5950cb6` | https://bauform-showcase.fly.dev/tool/94b9e5950cb6 |
| CSV Column Analyzer | 179 | `bd27747bedc1` | https://bauform-showcase.fly.dev/tool/bd27747bedc1 |
| JSON Validator | 131 | `4775e403851d` | https://bauform-showcase.fly.dev/tool/4775e403851d |
| Text Word Counter | 142 | `b5488dc4cd33` | https://bauform-showcase.fly.dev/tool/b5488dc4cd33 |
| Date Parser | 285 | `c230471f9c1c` | https://bauform-showcase.fly.dev/tool/c230471f9c1c |

**Average latency:** 547ms  
**Best latency:** 131ms (JSON Validator)  
**Worst latency:** 2000ms (CSV Email Validator with backend processing)

Latencies are single-sample point measurements per tool; percentile distributions are deferred to artifact schema v1.1 and are not reported in this paper.

**End-to-End Generation Time:**
- Average: 8-12 minutes from specification to deployed, tested tool
- Date Parser (most complex): 303 seconds (~5 minutes) generation time
- Includes: Code generation, containerization, cloud deployment, validation

**Consistency:**
- 100% of attempted tools (5/5) achieved production-ready status
- No manual intervention required
- All security gates passed automatically

**Note:** Each live tool has signed request/response checks in artifacts; see `links.json` in artifact repository.

### 4.4 Security Validation

All generated tools include comprehensive security measures validated by automated gates:

✅ **Input Validation:**
- File size limits per tool (5-10MB, see Appendix A and `limits.json`)
- Row/record limits per tool (≤100k rows, see Appendix A)
- File extension whitelisting
- Path traversal protection

✅ **Error Handling:**
- Generic error messages (no stack traces exposed)
- Graceful degradation on invalid inputs
- Proper HTTP status codes

✅ **Resource Management:**
- In-memory file processing (no temp files)
- Bounded memory usage
- Timeout protection

**Negative Testing:** CSV formula injection, path traversal, and oversize payloads are included in the negative test set; checksums available in artifacts.

**Manual Security Review:** All generated tools were manually reviewed by the author. No critical security issues were identified beyond what the automated gates already check.

### 4.5 Verification

All results are independently verifiable:

1. **Live Tools:** Visit the public URLs above to test tools directly
2. **Signed Results:** Download signed result bundles from artifact repository
3. **Verify Signatures:** Use provided verification scripts with public key
4. **Reproduce Tests:** Run provided test scripts against live tools

**Artifact Repository:** https://github.com/tekodu/bauform-evals

If a tool is offline, verification uses the signed bundles in the repository.

---

## 5. Discussion

### 5.1 Multi-Model Orchestration Effectiveness

Routing by task characteristics produced production-ready outputs across all evaluated tools. No comparative baselines are presented.

**Observable result:** 100% success rate across 5 diverse tools suggests the orchestration approach is effective, though larger-scale evaluation is needed to confirm generalization.

### 5.2 Security Validation

Validating security requirements through automated gates proves effective in our evaluation:

**All generated tools in our evaluation passed security gates without manual intervention**, suggesting this approach is practically effective for the tested domains.

### 5.3 Cryptographic Verification Value

Ed25519 signatures enable several important properties:

1. **Non-repudiation:** Results cannot be retroactively altered
2. **Independence:** Anyone can verify claims using only the public key
3. **Transparency:** Full test results and methodology are verifiable
4. **Scientific Integrity:** Enables reproducibility without trusting the generator

This represents a step toward **verifiable AI systems** where claims are cryptographically provable rather than requiring trust.

### 5.4 Limitations

**Scope:** Bauform targets data processing and file manipulation tools. It is not designed for:
- Complex multi-service architectures
- Database-backed web applications
- Real-time systems with hard latency requirements
- Tools requiring external API integrations

**Scale:** Current evaluation covers 5 tools across 5 domains. Larger-scale evaluation is needed to confirm results generalize broadly.

**Latency:** End-to-end time of 8-12 minutes is suitable for on-demand tool generation but not interactive development.

**Cost:** Multi-model orchestration incurs API costs (not disclosed).

### 5.5 Future Work

1. **Expanded Evaluation:** Test across more domains and edge cases
2. **Latency Percentiles:** Add p50/p95/p99 distributions in artifact schema v1.1
3. **Incremental Updates:** Enable modification of existing tools without full regeneration
4. **Broader Negative Testing:** Expand adversarial input corpus
5. **Formal Verification:** Explore integration with formal methods for stronger guarantees

---

## 6. Related Work

**Code Generation Systems:** GitHub Copilot [1], Amazon CodeWhisperer [2], and Replit Ghostwriter [3] provide inline code suggestions. Unlike these systems, Bauform generates complete, deployable applications with automated validation and cryptographic verification.

**LLM Benchmarks:** HumanEval [4], MBPP [5], and CodeContests [6] evaluate code generation on isolated problems. Our evaluation prioritizes end-to-end deployability and production-readiness over benchmark scores.

**Multi-Agent Systems:** AutoGPT [7] and MetaGPT [8] use multiple agents for complex tasks. Bauform's multi-model orchestration is lighter-weight, routing between foundation models based on task characteristics rather than simulating agent interactions.

**Formal Verification:** Tools like Dafny [9] and F* [10] provide mathematical guarantees of correctness. Bauform prioritizes practical deployability over formal proofs, using cryptographic signatures for result verification rather than code correctness.

**Trusted AI Systems:** Recent work on AI transparency [11] and verifiable ML [12] explores cryptographic techniques for AI trustworthiness. Our Ed25519 signing approach extends this to code generation, enabling independent verification of generated systems.

---

## 7. Conclusion

Bauform demonstrates that AI-powered code generation can produce **production-ready, deployable systems** through multi-model orchestration and systematic validation. Our evaluation shows 100% success rate (5/5 tools) passing rigorous functional, security, performance, and stability gates.

By prioritizing deployability over benchmark performance and providing cryptographic verification of all results, Bauform represents a step toward **verifiable AI systems** that practitioners can immediately use and independently validate.

**Key contributions:**
1. Multi-model orchestration for consistent production-ready outputs
2. Four-gate validation framework (functional, security, performance, stability)
3. Cryptographic verification with Ed25519 signatures
4. Complete public artifact repository for independent verification

All signed results, verification scripts, and live tool URLs are available at the artifact repository. Proprietary generation logic and orchestration mechanisms are withheld to preserve intellectual property while maximizing scientific reproducibility.

---

## 8. Reproducibility & Verification

### 8.1 What Is Public

**Available for Independent Verification:**
- **Included:** Signed result bundles (canonical JSON with sorted keys)
- **Included:** Ed25519 public key for signature verification
- **Included:** Verification scripts (Python, MIT License)
- **Included:** Live tool URLs for functional testing
- **Included:** Complete specifications for all test tools
- **Included:** Gate definitions and pass criteria
- **Included:** Per-tool limits and constraints (`limits.json`)
- **Included:** Request/response checksums (`links.json`)

**Artifact Repository:** https://github.com/tekodu/bauform-evals

### 8.2 What Is Proprietary

**Not Disclosed (Competitive IP):**
- **Not disclosed:** Generation engine source code
- **Not disclosed:** Multi-model orchestration logic and routing patterns
- **Not disclosed:** Pattern detection mechanisms
- **Not disclosed:** Deployment automation internals
- **Not disclosed:** Internal evaluation prompts/policies

### 8.3 Verification Steps

Anyone can verify our claims:

1. **Test Live Tools:** Visit public URLs, upload test files, verify functionality
2. **Verify Signatures:** Download signed results, run verification script with public key
3. **Review Specifications:** Compare tool behavior against published specs
4. **Reproduce Tests:** Run provided test suite against live tools

**One-command verification:**
```bash
git clone https://github.com/tekodu/bauform-evals
cd bauform-evals
./verify_all.sh
```

---

## 9 Beta API Access

A **public beta API** is available for research validation and experimentation.

**Beta Engine API:** `https://bauform-beta.fly.dev`

### Current Capabilities

- **Anonymous access:** Public endpoint for research validation
- **Hard caps:** 10 MB request body, 30 s timeout
- **Egress protection:** RFC1918/link-local/loopback/ULA blocked
- **No internal exposure:** Prompts and logs not exposed via API

### Coming Soon

- Authentication & API keys
- Usage tiers and quotas
- Per-user rate limiting

Contact for early access.

### Stability Notice

This is a monitored, revocable beta with no SLA. Endpoint and quotas may change without notice. **PII uploads prohibited.**

### Quick Start

**Check Service Health:**
```bash
curl https://bauform-beta.fly.dev/v1/healthz
```

**Generate a Tool:**
```bash
curl -X POST https://bauform-beta.fly.dev/v1/engine/generate \
  -H "Content-Type: application/json" \
  -d '{
    "spec": "Build a CSV validator",
    "max_iterations": 3,
    "generate_ui": true,
    "auto_deploy": false
  }'
# Returns: {"job_id":"<uuid>"}
```

**Check Job Status:**
```bash
curl https://bauform-beta.fly.dev/v1/engine/status/{job_id}
```

---

## Acknowledgments

This work was developed independently. We thank Anthropic and OpenAI for foundation model API access.

---

## References

[1] GitHub Copilot. https://github.com/features/copilot  
[2] Amazon CodeWhisperer. https://aws.amazon.com/codewhisperer/  
[3] Replit Ghostwriter. https://replit.com/site/ghostwriter  
[4] Chen et al. "Evaluating Large Language Models Trained on Code." arXiv:2107.03374, 2021.  
[5] Austin et al. "Program Synthesis with Large Language Models." arXiv:2108.07732, 2021.  
[6] Li et al. "Competition-Level Code Generation with AlphaCode." Science, 2022.  
[7] AutoGPT. https://github.com/Significant-Gravitas/AutoGPT  
[8] Hong et al. "MetaGPT: Meta Programming for Multi-Agent Collaborative Framework." arXiv:2308.00352, 2023.  
[9] Leino. "Dafny: An Automatic Program Verifier." LPAR, 2010.  
[10] Swamy et al. "Dependent Types and Multi-Monadic Effects in F*." POPL, 2016.  
[11] Doshi-Velez & Kim. "Towards A Rigorous Science of Interpretable Machine Learning." arXiv:1702.08608, 2017.  
[12] Ghodsi et al. "Safeguarded Learned Convex Optimization." L4DC, 2021.

---

## Appendix A: Tool Specifications

### CSV Email Validator
**Specification:** Build a CSV email validator. Upload a CSV file with an 'email' column to validate email addresses. Show validation status, statistics, and provide downloadable results.

**Limits:**
- Max file size: 10MB
- Max rows: 100,000

**Tool ID:** `94b9e5950cb6`  
**URL:** https://bauform-showcase.fly.dev/tool/94b9e5950cb6

### CSV Column Analyzer
**Specification:** Build a CSV column analyzer. Upload a CSV file and analyze each column: count total rows, for each column show unique values, most common value, data type. Display results in a table. Download results as JSON.

**Limits:**
- Max file size: 10MB
- Max rows: 100,000

**Tool ID:** `bd27747bedc1`  
**URL:** https://bauform-showcase.fly.dev/tool/bd27747bedc1

### JSON Validator
**Specification:** Build a JSON validator. Upload a JSON file and validate: correct syntax, structure depth, key-value pairs. Show validation status, any errors, structure summary. Download validation report as JSON.

**Limits:**
- Max file size: 5MB

**Tool ID:** `4775e403851d`  
**URL:** https://bauform-showcase.fly.dev/tool/4775e403851d

### Text Word Counter
**Specification:** Build a text word counter. Upload a text file and count: total words, unique words, word frequency (top 10). Show results in table. Download results as JSON.

**Limits:**
- Max file size: 10MB

**Tool ID:** `b5488dc4cd33`  
**URL:** https://bauform-showcase.fly.dev/tool/b5488dc4cd33

### Date Parser
**Specification:** Build a date parser. Upload a text file with dates in various formats. Extract all dates, show original format and parsed ISO 8601 format. Download results as JSON.

**Limits:**
- Max file size: 5MB

**Tool ID:** `c230471f9c1c`  
**URL:** https://bauform-showcase.fly.dev/tool/c230471f9c1c

---

## Appendix B: Verification Guide

### Step 1: Install Dependencies
```bash
pip install pynacl
```

### Step 2: Verify a Signed Result
```python
import json
from nacl.signing import VerifyKey
from nacl.encoding import HexEncoder

def canonical(obj) -> bytes:
    """Canonical JSON: compact, sorted keys."""
    return json.dumps(obj, separators=(",", ":"), sort_keys=True).encode("utf-8")

# Load public key (lowercase hex, single line, no whitespace)
public_key = "9c6ac19b20b1015a23f52344971d570a2a3d904fef51056f91a4c4d2191a05b1"
verify_key = VerifyKey(public_key, encoder=HexEncoder)

# Load signed bundle
with open('result.json.signed', 'r') as f:
    bundle = json.load(f)

# Extract signature
sig_with_prefix = bundle['sig']  # "ed25519:<hex>"
sig_hex = sig_with_prefix.split(":", 1)[-1]

# Verify
payload_bytes = canonical(bundle['payload'])
verify_key.verify(payload_bytes, bytes.fromhex(sig_hex))
print("Signature valid!")
```

### Step 3: Test Live Tools
```python
import requests

# Test CSV Email Validator
response = requests.get('https://bauform-showcase.fly.dev/tool/94b9e5950cb6')
assert response.status_code == 200
print("Tool accessible!")
```

---

**Public Key for Verification:**
```
9c6ac19b20b1015a23f52344971d570a2a3d904fef51056f91a4c4d2191a05b1
```

**Artifact Repository:** https://github.com/tekodu/bauform-evals

**Live Demo:** https://bauform-showcase.fly.dev

**Contact:** See artifact repository for contact information.

---

## License & Usage Restrictions

**Verification Scripts:** MIT License.

**Signed Artifacts (JSON bundles, checksums, limits):** Bauform Verification License (non-commercial verification only; no training; no reverse engineering; no derivative datasets).

**Restrictions on Artifacts:**
- ✅ Verification and scientific review: Permitted
- ✅ Citation in academic work: Permitted  
- ❌ Use for model training or fine-tuning: Prohibited without written permission
- ❌ Reverse engineering of methods: Prohibited
- ❌ Commercial use without licensing: Prohibited

For all inquiries: See artifact repository for contact information.

