<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PQBlocks/.github/main/profile/assets/banner-dark.svg">
    <img alt="PQBlocks: open, verified building blocks for the post-quantum transition" src="https://raw.githubusercontent.com/PQBlocks/.github/main/profile/assets/banner-light.svg" width="100%">
  </picture>
</p>

<h3 align="center">Post-quantum building blocks you can read, test and verify.</h3>

<p align="center">
  Standards-based post-quantum cryptography, migration tooling and quantum-inspired optimisation:<br>
  <b>41 packages published</b> across 5 areas (<b>35 on PyPI</b> + <b>6 on npm</b>), synced at
  <a href="https://pqblocks.github.io/packages/"><b>pqblocks.github.io/packages</b></a>.
</p>

<p align="center">
  <a href="#-what-pqblocks-covers"><b>Coverage</b></a> ·
  <a href="#-repositories"><b>Repositories</b></a> ·
  <a href="#-the-post-quantum-transition-mapped"><b>Transition map</b></a> ·
  <a href="#-standards-we-build-on"><b>Standards</b></a> ·
  <a href="#-quick-start"><b>Quick start</b></a> ·
  <a href="#-engineering-principles"><b>Principles</b></a> ·
  <a href="#-security--supply-chain"><b>Security</b></a> ·
  <a href="#-roadmap"><b>Roadmap</b></a>
</p>

<p align="center">
  <img alt="Licence: Apache-2.0" src="https://img.shields.io/badge/licence-Apache--2.0-0f172a?style=flat-square">
  <img alt="Standards: FIPS 203 / 204 / 205" src="https://img.shields.io/badge/NIST-FIPS%20203%20%C2%B7%20204%20%C2%B7%20205-22d3ee?style=flat-square">
  <img alt="Vectors: ACVP and Wycheproof" src="https://img.shields.io/badge/vectors-ACVP%20%C2%B7%20Wycheproof-38bdf8?style=flat-square">
  <a href="https://pypi.org/search/?q=pqblocks"><img alt="PyPI: 35 packages" src="https://img.shields.io/badge/PyPI-35%20packages-3776ab?style=flat-square"></a>
  <a href="https://www.npmjs.com/search?q=%40pqblocks"><img alt="npm: 6 packages" src="https://img.shields.io/badge/npm-6%20packages-cb3837?style=flat-square"></a>
  <a href="https://pqblocks.github.io/packages/"><img alt="Docs: pqblocks.github.io" src="https://img.shields.io/badge/docs-pqblocks.github.io-a78bfa?style=flat-square"></a>
  <img alt="Status: Stable" src="https://img.shields.io/badge/status-Stable-059669?style=flat-square">
</p>

<p align="center">
  <sub>The PQBlocks MCP server is listed on</sub><br>
  <a href="https://glama.ai/mcp/servers/PQBlocks/pqblocks-mcp"><img alt="Glama quality score" src="https://glama.ai/mcp/servers/PQBlocks/pqblocks-mcp/badges/score.svg"></a>
  <a href="https://m8ven.ai/mcp/pqblocks-pqblocks-mcp-vqbf6x?s=readme"><img alt="M8ven score" src="https://m8ven.ai/badge/mcp/pqblocks-pqblocks-mcp-vqbf6x?v=79aca79d6dff4989a5d9d0ae38c48430"></a>
  <a href="https://mcpservers.org/servers/pqblocks/pqblocks-mcp"><img alt="Listed on mcpservers.org" src="https://mcpservers.org/badge.svg"></a>
  <a href="https://www.tensorblock.co/mcp/servers/github-pqblocks-pqblocks-mcp-359610b6"><img alt="TensorBlock MCP index" src="https://img.shields.io/badge/TensorBlock-MCP%20index-111827?style=flat-square"></a>
  <a href="https://pqblocks.github.io/find-us/"><img alt="All listings" src="https://img.shields.io/badge/all%20listings-pqblocks.github.io%2Ffind--us-a78bfa?style=flat-square"></a>
</p>

---

## 🧭 Why PQBlocks

A cryptographically relevant quantum computer would break RSA, Diffie–Hellman and elliptic-curve cryptography: the algorithms behind almost every TLS session, signature and encrypted archive today. Data captured now can be decrypted later (*harvest now, decrypt later*).

NIST has standardised the replacements: **ML-KEM** (FIPS 203), **ML-DSA** (FIPS 204) and **SLH-DSA** (FIPS 205). Swapping algorithms is the easy part. A real migration also needs:

| The transition needs… | Because… |
|---|---|
| **Inventory** | You cannot migrate cryptography you have not found. |
| **Correct implementations** | A wrong ML-KEM is worse than none. Conformance must be proven against official vectors. |
| **Interoperable formats** | Larger keys, ciphertexts and signatures must travel through real protocols and file formats. |
| **Hybrid modes** | Pairing post-quantum with proven classical algorithms keeps security if either one fails. |
| **Verification** | "We upgraded a library" is not proof that every path moved. |

**PQBlocks builds those pieces.** Each one is a small, independently installable package (via PyPI, npm, or C-backed SDKs) that does one job well, is tested against official vectors where they exist, and tells you plainly what it does **not** do.

---

## 🧩 What PQBlocks covers

PQBlocks is an ecosystem, not a single library. Every package belongs to one of five areas of the post-quantum transition (**41 packages total**, all synced in the [live package catalog](https://pqblocks.github.io/packages/)):

<table>
<tr>
<td width="20%" valign="top" align="center"><h3>🔐</h3><b><a href="https://pqblocks.github.io/packages/crypto/">PQ cryptography</a></b><br><sub>8 packages</sub></td>
<td width="20%" valign="top" align="center"><h3>🧾</h3><b><a href="https://pqblocks.github.io/packages/migration/">Migration &amp; readiness</a></b><br><sub>12 packages</sub></td>
<td width="20%" valign="top" align="center"><h3>📡</h3><b><a href="https://pqblocks.github.io/packages/interop/">Interoperability</a></b><br><sub>5 packages</sub></td>
<td width="20%" valign="top" align="center"><h3>🔬</h3><b><a href="https://pqblocks.github.io/packages/conformance/">Conformance</a></b><br><sub>6 packages</sub></td>
<td width="20%" valign="top" align="center"><h3>🌀</h3><b><a href="https://pqblocks.github.io/packages/optimization/">Quantum-inspired</a></b><br><sub>10 packages</sub></td>
</tr>
<tr>
<td valign="top">ML-KEM, ML-DSA and SLH-DSA through maintained implementations; hybrid key exchange and signatures; Sigstore ML-DSA / DSSE verification; safe defaults for files, tokens and certificates.</td>
<td valign="top">Find the cryptography in source, binaries and X.509 estates; produce CycloneDX 1.6 CBOMs; map CNSA 2.0, OMB M-26-15 and NIST IR 8547 deadlines; score readiness and enforce CI gates.</td>
<td valign="top">Wire formats, JOSE / JWE, X.509 / PKCS#10 CSRs with Proof of Possession, and TLS 1.3 hybrid key exchange: carrying larger post-quantum keys, ciphertexts and signatures through real protocols.</td>
<td valign="top">Run official NIST ACVP and Wycheproof vectors in Python and Node.js, validate CycloneDX CBOMs against CCF conformance levels, verify browser/Node PQC chains, and cross-check implementations.</td>
<td valign="top">Classical solvers modelled on quantum dynamics, such as Ising and QUBO, annealing and bifurcation. Kept strictly separate from security: <b>no cryptographic claims</b>.</td>
</tr>
</table>

### Where you get them

| Channel | Naming | What ships there |
|---|---|---|
| 🐍 **PyPI** (`35` packages) | `pqblocks-<name>` / `import pqblocks_<name>` | Python libraries, CLIs and C-backed SDKs |
| 📦 **npm** (`6` packages) | `@pqblocks/<name>` | JavaScript / TypeScript modules for Node.js and the browser |
| 📚 **Docs & catalog** | [`pqblocks.github.io/packages`](https://pqblocks.github.io/packages/) | Synced docs for all 41 packages, [`catalog.json`](https://pqblocks.github.io/catalog.json) and [`llms.txt`](https://pqblocks.github.io/llms.txt) |

Each repository is named for what it does (`cbom-scanner`, `aq-cbom-ccf`, …). The package names carry the `pqblocks` prefix or `@pqblocks/` scope, so an install line always tells you where the code comes from.

---

## 📚 Repositories

Browse the full, always-current catalogue by area on GitHub or in the [documentation portal](https://pqblocks.github.io/packages/).

<p align="center">
  <a href="https://github.com/orgs/PQBlocks/repositories?q=topic%3Apq-crypto"><img alt="PQ cryptography" src="https://img.shields.io/badge/%F0%9F%94%90%20PQ%20cryptography-browse-0f172a?style=for-the-badge"></a>
  <a href="https://github.com/orgs/PQBlocks/repositories?q=topic%3Apq-migration"><img alt="Migration and readiness" src="https://img.shields.io/badge/%F0%9F%A7%BE%20Migration%20%26%20readiness-browse-0f172a?style=for-the-badge"></a>
  <a href="https://github.com/orgs/PQBlocks/repositories?q=topic%3Apq-interop"><img alt="Interoperability" src="https://img.shields.io/badge/%F0%9F%93%A1%20Interoperability-browse-0f172a?style=for-the-badge"></a>
  <a href="https://github.com/orgs/PQBlocks/repositories?q=topic%3Apq-conformance"><img alt="Conformance" src="https://img.shields.io/badge/%F0%9F%94%AC%20Conformance-browse-0f172a?style=for-the-badge"></a>
  <a href="https://github.com/orgs/PQBlocks/repositories?q=topic%3Aquantum-inspired"><img alt="Quantum-inspired" src="https://img.shields.io/badge/%F0%9F%8C%80%20Quantum--inspired-browse-0f172a?style=for-the-badge"></a>
  <a href="https://pqblocks.github.io/packages/"><img alt="All 41 packages" src="https://img.shields.io/badge/All%2041%20packages-docs%20%E2%86%92-22d3ee?style=for-the-badge"></a>
</p>

### ⭐ Start here

Flagship packages across all five areas, with direct links to GitHub, PyPI / npm and synced package docs:

| Area | Repository | Registry | Docs | What it does |
|---|---|---|---|---|
| 🔐 PQ crypto | [hybrid-sdk](https://github.com/PQBlocks/hybrid-sdk) | PyPI: [`pqblocks-core`](https://pypi.org/project/pqblocks-core/) | [`packages/core`](https://pqblocks.github.io/packages/core/) | Post-quantum hybrid cryptography core SDK with C shared libraries and policy enforcement |
| 🔐 PQ crypto | [sigstore-ml-dsa](https://github.com/PQBlocks/sigstore-ml-dsa) | PyPI: [`pqblocks-sigstore-ml-dsa`](https://pypi.org/project/pqblocks-sigstore-ml-dsa/) | [`packages/sigstore-ml-dsa`](https://pqblocks.github.io/packages/sigstore-ml-dsa/) | FIPS 204 ML-DSA verification and DSSE / Rekor protocol glue for Sigstore |
| 🧾 Migration | [cbom-scanner](https://github.com/PQBlocks/cbom-scanner) | PyPI: [`pqblocks-scan`](https://pypi.org/project/pqblocks-scan/) | [`packages/scan`](https://pqblocks.github.io/packages/scan/) | Scan source code or TLS endpoints and emit CycloneDX 1.6 CBOM, SARIF 2.1.0 and readiness grade |
| 🧾 Migration | [binary-deadline-cbom](https://github.com/PQBlocks/binary-deadline-cbom) | PyPI: [`pqblocks-binary-cbom`](https://pypi.org/project/pqblocks-binary-cbom/) | [`packages/binary-cbom`](https://pqblocks.github.io/packages/binary-cbom/) | Scan ELF/PE binaries and OCI layers, map OMB M-26-15 / NIST IR 8547 deadlines, emit CycloneDX 1.6 CBOM |
| 📡 Interop | [pqc-wireformat](https://github.com/PQBlocks/pqc-wireformat) | PyPI: [`pqblocks-wire`](https://pypi.org/project/pqblocks-wire/) | [`packages/wire`](https://pqblocks.github.io/packages/wire/) | Length-prefixed container format (`PQCWF1`) for ML-KEM ciphertexts and ML-DSA / SLH-DSA signatures |
| 🔬 Conformance | [acvp-conformance](https://github.com/PQBlocks/acvp-conformance) | PyPI: [`pqblocks-acvp`](https://pypi.org/project/pqblocks-acvp/) | [`packages/acvp`](https://pqblocks.github.io/packages/acvp/) | Cross-implementation NIST ACVP conformance harness for FIPS 203 (ML-KEM) and FIPS 204 (ML-DSA) |
| 🔬 Conformance | [aq-cbom-ccf](https://github.com/PQBlocks/aq-cbom-ccf) | npm: [`@pqblocks/aq-cbom-ccf`](https://www.npmjs.com/package/@pqblocks/aq-cbom-ccf) | [`packages/aq-cbom-ccf`](https://pqblocks.github.io/packages/aq-cbom-ccf/) | Validate CycloneDX 1.6 CBOMs against the Applied Quantum CBOM Profile & CCF (`L1`–`L6`) |
| 🔬 Conformance | [browser-pqc-verifier](https://github.com/PQBlocks/browser-pqc-verifier) | npm: [`@pqblocks/browser-pqc-verifier`](https://www.npmjs.com/package/@pqblocks/browser-pqc-verifier) | [`packages/browser-pqc-verifier`](https://pqblocks.github.io/packages/browser-pqc-verifier/) | Post-quantum certificate and chain verifier for browsers and Node.js using ML-DSA / SLH-DSA |
| 🌀 Quantum-inspired | [simulated-bifurcation](https://github.com/PQBlocks/simulated-bifurcation) | PyPI: [`pqblocks-bifurcation`](https://pypi.org/project/pqblocks-bifurcation/) | [`packages/bifurcation`](https://pqblocks.github.io/packages/bifurcation/) | Ballistic and discrete Simulated Bifurcation heuristic solver for Ising / QUBO problems (non-cryptographic) |

All 41 packages are **Stable** releases. Each repository documents its exact scope and limits in its `README.md` and `SECURITY_NOTES.md`.

---

## 🗺️ The post-quantum transition, mapped

```mermaid
flowchart LR
    A["🧾 Discover<br/>what cryptography<br/>is in use"] --> B["📐 Decide<br/>standard algorithms,<br/>hybrid modes, policy"]
    B --> C["🔐 Migrate<br/>to PQ and hybrid<br/>primitives"]
    C --> D["📡 Interoperate<br/>formats, tokens,<br/>certificates, TLS"]
    D --> E["🔬 Prove<br/>conformance and<br/>completeness"]
    E -.->|continuous| A
    classDef stage fill:#0f172a,stroke:#22d3ee,color:#e2e8f0;
    class A,B,C,D,E stage;
```

| Stage | PQBlocks today |
|---|---|
| Discover | `cbom-scanner`, `pqc-lint`, `binary-deadline-cbom`, `cbom-enricher`, `cnsa2-cbom-auditor`, `cnsa2-pki-auditor` |
| Decide | `crypto-policy-engine`, `crypto-deprecation`, `cnsa-evidence-pack`, `pqc-compat-registry`, `jwe-policy-auditor` |
| Migrate | `fips-pqc-primitives`, `hybrid-file-encryption`, `hybrid-sdk`, `pqblock-qse-sdk`, `hybrid-jose`, `fips-dualmode`, `hybrid-cert-validator`, `sigstore-ml-dsa` |
| Interoperate | `pqc-wireformat`, `hybrid-jwe`, `tls-hybrid-interop`, `tls-hybrid-fuzzer`, `mlkem-csr-pop` |
| Prove | `acvp-conformance`, `pqc-acvp-runner`, `aq-cbom-ccf`, `cbom-ccf`, `browser-pqc-verifier`, `fips-boundary-validator`, `crypto-agility` |

---

## 📐 Standards we build on

| Area | Standards and formats |
|---|---|
| Algorithms | NIST **FIPS 203** (ML-KEM) · **FIPS 204** (ML-DSA) · **FIPS 205** (SLH-DSA) · RFC 7748 (X25519) |
| Test vectors | NIST **ACVP** · **Wycheproof** |
| Inventory &amp; reporting | **CycloneDX 1.5 / 1.6** CBOM · **SARIF 2.1.0** · **CCF** Conformance Statement |
| Formats &amp; protocols | JOSE / JWE (RFC 7516) · X.509 / PKCS#10 (RFC 9883) · TLS 1.3 hybrid key exchange (RFC 10024) · Sigstore **DSSE / Rekor** |
| Policy &amp; deadlines | NSA **CNSA 2.0** · **OMB M-26-15** · **NIST IR 8547** · NIST SP 800-131A · BSI TR-02102-1 |

Every repository's `EVIDENCE.md` maps each standard it uses to the exact code that implements it, with links to the primary source. If a repository does not implement part of a standard, its docs say so.

---

## ⚡ Quick start

> All **41 packages** are live on **PyPI** (`35` packages: `pip install pqblocks-<name>`) and **npm** (`6` packages: `npm install @pqblocks/<name>`). Browse every package's install command and API reference at [pqblocks.github.io/packages](https://pqblocks.github.io/packages/).

### 🐍 Python (PyPI)

<details open>
<summary><b>Inventory a codebase &amp; emit CycloneDX 1.6 CBOM</b>: <code>pip install pqblocks-scan</code></summary>

```python
from pqblocks_scan.discovery import Discovery
from pqblocks_scan.scorer import CARSScorer
from pqblocks_scan.cbom import CBOMGenerator

src = "import hashlib\nh = hashlib.sha1(b'x').hexdigest()\nfrom pqcrypto.kem import ml_kem_768\n"
assets = Discovery().discover_source(src, "app.py").assets
print([(a.algorithm, a.line_number, a.is_quantum_vulnerable) for a in assets])
# [('ML-KEM-768', 3, False), ('SHA-1', 2, True)]
grade = CARSScorer.evaluate(assets)
print(grade.score, grade.letter)                      # 55.5 C
print(CBOMGenerator.generate(assets)["specVersion"])  # 1.6
```
</details>

<details>
<summary><b>Sign &amp; verify Sigstore DSSE envelopes with FIPS 204 ML-DSA-65</b>: <code>pip install pqblocks-sigstore-ml-dsa</code></summary>

```python
from pqblocks_sigstore_ml_dsa import (
    MLDSASigner,
    assemble_dsse,
    dsse_pae,
    verify_rekor_inclusion,
)

signer = MLDSASigner.generate(level="ML-DSA-65")
payload = b'{"_type": "https://in-toto.io/Statement/v1", "subject": []}'
payload_type = "application/vnd.in-toto+json"

pae = dsse_pae(payload_type, payload)
signature = signer.sign(pae, context="sigstore-bundle-v1")
envelope = assemble_dsse(signature, payload, payload_type)

verifier = signer.public_key()
assert verifier.verify(signature, pae, context="sigstore-bundle-v1") is True

rekor_entry = {
    "uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
    "integratedTime": "2026-12-07T06:00:00Z",
    "logIndex": 1001,
}
assert verify_rekor_inclusion(envelope, rekor_entry) is True
print(f"ML-DSA-65 OK: sig_bytes={len(signature)}")
```
</details>

<details>
<summary><b>Carry an ML-KEM-768 ciphertext in PQCWF1 wire format</b>: <code>pip install pqblocks-wire</code></summary>

```python
from pqblocks_wire import (generate_mlkem_keypair, encapsulate_mlkem, decapsulate_mlkem,
                           encode_wire_format, decode_wire_format)

pk, sk = generate_mlkem_keypair("ML-KEM-768")
ct, ss_sender = encapsulate_mlkem(pk, "ML-KEM-768")
frame = encode_wire_format(mlkem_ciphertext=ct, payload=b"hello")
received = decode_wire_format(frame)
ss_receiver = decapsulate_mlkem(sk, received.mlkem_ciphertext, "ML-KEM-768")
print(ss_sender == ss_receiver, received.payload)       # True b'hello'
```
</details>

<details>
<summary><b>Prove conformance with NIST ACVP vectors</b>: <code>pip install pqblocks-acvp</code></summary>

```python
from pqblocks_acvp.runner import build_golden_session
from pqblocks_acvp.harness import ConformanceHarness
from pqblocks_acvp.adapters.reference import ReferencePQCAdapter

reports = ConformanceHarness([ReferencePQCAdapter()]).run_session(build_golden_session())
rep = reports["Reference-FIPS-Oracle"]
print(rep.total_attempted, rep.passed, rep.denominator_verified)   # 4 4 True
```
</details>

<details>
<summary><b>Solve an Ising problem (quantum-inspired, non-cryptographic)</b>: <code>pip install pqblocks-bifurcation</code></summary>

```python
import numpy as np
from pqblocks_bifurcation.solver import SimulatedBifurcationSampler

spins, energy = SimulatedBifurcationSampler(seed=42, mode="dSB").sample_ising(
    np.array([[0.0, -1.0], [-1.0, 0.0]]), np.array([0.5, -0.5]))
print(spins, energy)                                     # [1 1] -1.0
```
</details>

### 📦 TypeScript / JavaScript (npm)

<details open>
<summary><b>Validate a CycloneDX 1.6 CBOM against Applied Quantum CCF</b>: <code>npm install @pqblocks/aq-cbom-ccf</code></summary>

```javascript
import { validateCcbom } from '@pqblocks/aq-cbom-ccf';

const bom = {
  bomFormat: 'CycloneDX',
  specVersion: '1.6',
  version: 1,
  metadata: { component: { name: 'payments-api', version: '1.0.0' } },
  components: [{
    type: 'library',
    name: 'tls-kem-module',
    version: '1.0.0',
    properties: [
      { name: 'appliedquantum:algorithm:kem', value: 'ML-KEM-768' },
      { name: 'appliedquantum:algorithm:signature', value: 'ML-DSA-65' },
      { name: 'appliedquantum:conc:evidenceTier', value: 'internal' },
      { name: 'appliedquantum:conc:serviceRef', value: 'svc-payments-01' },
      { name: 'appliedquantum:pki:trustAnchorRef', value: 'ta-root-ca' },
      { name: 'appliedquantum:path:negotiatedOutcome', value: 'pqc' },
      { name: 'appliedquantum:pqc:vulnerabilityStatus', value: 'not-known-quantum-vulnerable' }
    ]
  }]
};

const report = validateCcbom(bom, { level: 'L1' });
console.log({ valid: report.valid, status: report.status, exitCode: report.exitCode });
// { valid: true, status: 'ok', exitCode: 0 }
```
</details>

<details>
<summary><b>Run FIPS 203 ML-KEM-768 ACVP verification &amp; taxonomy</b>: <code>npm install @pqblocks/pqc-acvp-runner</code></summary>

```javascript
import {
  MLKEM768KeyGenLengthVerifier,
  classifyResult,
  summarizeTaxonomy,
} from '@pqblocks/pqc-acvp-runner';

const verifier = new MLKEM768KeyGenLengthVerifier();
const seed = new Uint8Array(64).fill(0x42);
const keys = verifier.keyGen(seed);

console.log(`ML-KEM-768 key generated: pk=${keys.publicKey.length}B, sk=${keys.secretKey.length}B`);
const taxonomy = summarizeTaxonomy([classifyResult({ tcId: 1 }, { matches: true, error: null })]);
console.log('Taxonomy classification:', taxonomy);
```
</details>

<details>
<summary><b>Look up FIPS 203/204/205 OIDs &amp; validate parameter sizes</b>: <code>npm install @pqblocks/pqc-compat-registry</code></summary>

```javascript
import {
  algorithms,
  parse_oid,
  get_oid_by_algorithm,
  validate_parameter_sizes,
} from '@pqblocks/pqc-compat-registry';

const kem = algorithms['ml-kem-768'];
console.log(kem.oid_dotted, kem.key_length);               // '2.16.840.1.101.3.4.4.2' 1184
console.log(parse_oid('2.16.840.1.101.3.4.3.19').algorithm); // 'ml-dsa-87'
console.log(get_oid_by_algorithm('slh-dsa-shake-256f'));     // '2.16.840.1.101.3.4.3.31'
console.log(validate_parameter_sizes('ml-dsa-44', {
  public_key: 2560, private_key: 1312, signature: 2420
}).valid);                                                   // true
```
</details>

<details>
<summary><b>Audit X.509 certificate estates against CNSA 2.0</b>: <code>npm install @pqblocks/cnsa2-pki-auditor</code></summary>

```javascript
import { auditEstate } from '@pqblocks/cnsa2-pki-auditor';

const result = await auditEstate({
  paths: [],
  deadline: '2030-12-31',
  scanDate: '2026-11-20',
});

console.log('Audited certificates:', result.summary.total);
console.log('Errors:', result.summary.errors);
```
</details>

---

## 🧱 Engineering principles

<table>
<tr><td>🚫</td><td><b>No new cryptography.</b> We implement and wrap standardised, peer-reviewed algorithms only, through maintained libraries such as liboqs, pyca/cryptography and <code>@noble/post-quantum</code>. See the <a href="https://github.com/PQBlocks/.github/blob/main/CRYPTO-POLICY.md">cryptography policy</a>.</td></tr>
<tr><td>🌐</td><td><b>Same bar in every ecosystem.</b> PyPI, npm and SDK releases follow one checklist: official vectors, fresh-install tests, leak-free docs, a security review and a published verification report.</td></tr>
<tr><td>🎯</td><td><b>Official vectors are the reference.</b> Correctness is checked against NIST ACVP and Wycheproof vectors, vendored byte-for-byte with their source.</td></tr>
<tr><td>🔗</td><td><b>Hybrid by default.</b> Post-quantum is paired with classical where protocols allow it. Downgrades are explicit, never silent.</td></tr>
<tr><td>🧪</td><td><b>Tested as users install it.</b> Every release is built, installed from its own artifact into a clean environment, and verified on supported Python (3.10+) and Node.js runtimes, examples included.</td></tr>
<tr><td>📊</td><td><b>Benchmarks with losing cases.</b> We publish where we lose and where comparisons are not like-for-like.</td></tr>
<tr><td>🪪</td><td><b>Honest limits.</b> Every package is self-verified and says so. Constant-time status, side-channel posture and audit status are written down. Nothing here claims CMVP or FIPS 140-3 validation.</td></tr>
</table>

### What every repository ships

| File | What it gives you |
|---|---|
| `README.md` | What it does, when to use it, a runnable example, the real API |
| `TESTING.md` | Fresh test results per runtime, coverage, official vectors used |
| `BENCHMARKS.md` | Setup, raw results, losing cases, fairness caveats, how to reproduce |
| `EVIDENCE.md` | Standards and papers, mapped to the code that implements them |
| `VERIFICATION_REPORT.md` | What was checked, how, and the defects found and fixed |
| `SECURITY_NOTES.md` | What it protects and what it does not, open review findings |
| `USE_CASES.md` | Real scenarios with runnable snippets |
| `AGENTS.md` | Correct usage for AI coding assistants |

---

## 🛡️ Security &amp; supply chain

- **Private vulnerability reporting** is enabled on every repository. Please report issues there, never in public. See the [security policy](https://github.com/PQBlocks/.github/blob/main/SECURITY.md) (acknowledgement within 3 working days, coordinated disclosure normally within 90 days).
- **Secret scanning with push protection**, **Dependabot alerts** and **protected `main` branches** are active across the organisation.
- **Live registry publishing &amp; attestation:** all **35 Python packages** ship on **PyPI** and all **6 JavaScript / TypeScript packages** ship on **npm**. Release workflows use **Trusted Publishing / OIDC** where supported, SHA-pinned GitHub Actions, **CycloneDX 1.6 CBOM / SBOM** generation (`pqblocks-scan`, `pqblocks-binary-cbom`), **CCF** CBOM conformance checks (`@pqblocks/aq-cbom-ccf`), and **FIPS 204 ML-DSA** DSSE / Rekor verification (`pqblocks-sigstore-ml-dsa`).
- **Clear security claims:** packages are self-verified, not externally audited, and **not CMVP or FIPS 140-3 validated**. See each package's `SECURITY_NOTES.md` before deploying in regulated environments.

---

## 🛣️ Roadmap

| Track | Live now (41 packages) | Next |
|---|---|---|
| 🔐 PQ cryptography (`8`) | FIPS 203/204/205 primitives · native C hybrid SDK (`pqblocks-core`) · QSE SDK (`pqblocks-qse-sdk`) · hybrid file encryption · hybrid JOSE · composite cert validator · Sigstore ML-DSA (`pqblocks-sigstore-ml-dsa`) | SDKs for Go, Rust and Java |
| 🧾 Migration &amp; readiness (`12`) | Source &amp; binary CycloneDX 1.6 CBOM (`pqblocks-scan`, `pqblocks-binary-cbom`) · CNSA 2.0 / OMB M-26-15 / NIST IR 8547 PKI &amp; CBOM auditors (PyPI + npm) · static taint lint · policy-as-code · crypto-agility CI gates | Hosted readiness services |
| 📡 Interoperability (`5`) | `PQCWF1` wire format · hybrid JWE · TLS 1.3 hybrid interop &amp; fuzzer · ML-KEM CSR proof-of-possession (RFC 9883) | Framework adapters (FastAPI, Django, Express) |
| 🔬 Conformance (`6`) | ACVP &amp; Wycheproof runners (Python &amp; npm) · Applied Quantum CBOM CCF validators (Python &amp; npm) · browser/Node PQC chain verifier (`@pqblocks/browser-pqc-verifier`) · FIPS boundary validator | SLH-DSA (FIPS 205) ACVP vectors · cross-implementation interop matrix |
| 🌀 Quantum-inspired (`10`) | Simulated Bifurcation (dense &amp; sparse) · SA · SQA · adaptive schedule · digital &amp; population annealing · QIEA · QUBO core &amp; benchmark harness | – |
| 📦 Ecosystems | **PyPI (35)** · **npm (6)** · native C shared-library SDK (`pqblocks-core`) | Go, Rust and Java SDKs |
| 🧭 Developer experience | `AGENTS.md` in every repo · [pqblocks.github.io](https://pqblocks.github.io/packages/) · `catalog.json` · `llms.txt` · recipes &amp; MCP guide | – |

A package moves to release only when its tests, official vectors, fresh-install checks and security review all pass.

---

## 🤝 Contributing

Issues, reviews and pull requests are welcome, from cryptographers and practitioners alike. Start with [CONTRIBUTING.md](https://github.com/PQBlocks/.github/blob/main/CONTRIBUTING.md) and the [cryptography policy](https://github.com/PQBlocks/.github/blob/main/CRYPTO-POLICY.md). Our [code of conduct](https://github.com/PQBlocks/.github/blob/main/CODE_OF_CONDUCT.md) applies in every space.

<details>
<summary><b>FAQ</b></summary>

**Which languages do you support?**
Python (`35` packages on PyPI, including native C-backed SDKs) and JavaScript / TypeScript (`6` packages on npm for Node.js and browsers). SDKs for Go, Rust and Java are on the roadmap.

**Are PQBlocks packages stable and ready to use?**
Yes. All **41 packages** (`35` on PyPI + `6` on npm) are published as **Stable** releases and tested against official NIST ACVP / Wycheproof vectors where they exist. They are self-verified, not externally audited, and not CMVP or FIPS 140-3 validated — read each repository's `SECURITY_NOTES.md` for exact scope and limits.

**Do you implement ML-KEM yourselves?**
No. We wrap maintained implementations (for example liboqs, pyca/cryptography and `@noble/post-quantum`) and test our integration against official vectors. Where a pure-Python reference is used, for example as a conformance oracle in `pqblocks-acvp`, it is stated.

**Is anything here CMVP or FIPS 140-3 validated?**
No. "Implements FIPS 203 / 204 / 205" and "FIPS 140-3 / CMVP validated" are different claims, and we never claim FIPS 140-3 or CMVP validation.

**What is "quantum-inspired" optimisation?**
Classical heuristic solvers modelled on quantum dynamics, such as Simulated Bifurcation and Simulated Quantum Annealing. They run on ordinary CPUs, provide no cryptographic security, and are kept strictly separate from the cryptography packages.

</details>

---

<p align="center">
  <sub><b>PQBlocks</b> · Post-Quantum Building Blocks · Apache-2.0 · <a href="https://pqblocks.github.io/packages/">Docs</a> · <a href="https://github.com/PQBlocks/.github/blob/main/SECURITY.md">Security</a> · <a href="https://github.com/PQBlocks/.github/blob/main/CRYPTO-POLICY.md">Cryptography policy</a></sub>
</p>
