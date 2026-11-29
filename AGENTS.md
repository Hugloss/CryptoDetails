# AGENTS.md — CryptoDetails

> Repository-wide agent/contributor instructions. This is a **public collection of cryptography and mathematics notebooks** (RSA, modular arithmetic, ZKP, SD-JWT, JSON-LD, verifiable credentials and Hashwire). It is a learning/research notebook archive, **not** a certified production security library, wallet or credential provider.

## Mission and file ownership

Each `*.ipynb` is an independent instructional experiment. Keep mathematical notation, code and explanation consistent; separate simplified demonstrations from secure standards-compliant implementations. There is no root `README.md` or unified packaging/test runner currently, and agents must not invent compatibility claims for untouched notebooks.

| Area | Focus | What to preserve |
| --- | --- | --- |
| `Basics_*.ipynb`, `Bezout_*.ipynb` | Integer arithmetic, Bezout identity, divmod, timing, number-theory proofs | Exact arithmetic, valid theorem assumptions and independently checked examples |
| `RSA_*.ipynb` | RSA tutorial/code and toy factorization examples | Explicit *educational* security warnings; no production private keys, real attack automation or unsafe defaults represented as secure |
| `ZKP_CL_*.ipynb` | CL signatures and zero-knowledge proof predicate demonstrations | Witness/statement separation, binding/verification, domain parameters and transcript soundness assumptions |
| `SDJWT_*.ipynb` | Selective disclosure JWT and claim projection examples | Clear issuer/holder/verifier trust boundaries and honest verification outcomes |
| `vcJSONLD/*.ipynb` | JSON-LD contexts, expansion, W3C credential models, selective disclosure wrappers | Canonicalization, safe contexts, authority and standards version distinctions |
| `Hashwire_*.ipynb` | Introductory Hashwire/hash-chain/commitment explanations | Separate educational examples from the published [hashWire](https://github.com/Hugloss/hashWire) package authority |

## Essential mathematical and security discipline

1. **Never treat a code cell result as a security proof.** State exact mathematical assumptions, prime/composite domains, modulus size, entropy, hash/KDF properties, threat model and supported protocols. Make proofs checkable with independent verification.
2. Prefer Python exact integers and explicit modular arithmetic for Bezout/CRT/RSA. Floating-point `log`/root approximations must not silently decide cryptographic digit lengths, primality, modular invertibility or equality.
3. For demonstrations of RSA, use **synthetic intentionally small** example moduli, clearly labeled as insecure teaching data. Never put real keys, leaked credentials or sensitive ciphertexts in a public notebook, and do not provide an implicit production key-generation helper.
4. Zero-knowledge examples must distinguish public statement, private witness, challenge, response and verifier decision. A successful hand-picked equality is not proof of zero-knowledge, soundness or malicious-verifier security.
5. Selective disclosure and JSON-LD examples must distinguish text parsing from cryptographic credential authenticity, trusted issuer verification, schema validity, revocation and legitimate authorization. A parsed or apparently signed payload is not necessarily trusted.
6. Handle network/context resolution carefully. Remote JSON-LD contexts, DID endpoints and credential schemas can be mutable or untrusted; pin tested contexts, use cached/synthetic copies when appropriate, and avoid automatic network calls on notebook import.
7. Check all secret-handling paths. No access tokens, private keys, real identity credentials, patient/student data, login cookies, personally identifying demo documents, unreleased proprietary methods or full production signature traces in cell outputs or Git history.
8. Existing notebook names and execution order are part of their instructional navigation. Do not refactor unrelated notebooks into one framework or replace verified examples with unmeasured "cleaner" code.
9. When adjusting demonstrations, include small negative controls: wrong witness, changed message, noninvertible modulus, malformed disclosure, expired/incorrect issuer and altered hash. A proper verifier must reject at least the relevant invalid cases.
10. Keep a clear distinction between public-domain mathematical facts and licenses/rights for copied standard text, libraries or sample credentials. Cite primary technical specifications where appropriate.

## Related public research project boundary

The separately published [hashWire](https://github.com/Hugloss/hashWire) package owns the `hashwire` Python API, implementation, versioning and PyPI release. Notebook examples here **consume or illustrate** that API; do not duplicate or silently fork production commitment code. If a notebook reveals a real implementation defect, verify it against the exact package revision and file a scoped fix there with regression tests.

Other math/factorization experiments may live in different repositories. Do not copy unrelated private moduli, raw datasets or research checkpoints into this public notebook collection just to illustrate a theorem.

## Running and editing notebooks safely

- Determine the exact notebook dependencies and Python versions from its cells; there is no global lockfile or single `uv sync` environment for all notebooks.
- Use a temporary isolated Python environment with small fictional test inputs. No automatic internet data retrieval, real key access, large primality/factoring sweeps, wallet/credential API calls or background benchmarking during docs-only work.
- Before committing, clear volatile cell outputs, file paths, execution counts, environment details, model snapshots, secrets and user-specific identifiers. Preserve informative code and mathematical explanations.
- Validate narrative statements against the actual tested code; label illustrative pseudocode versus fully runnable cells. An example with one verified proof instance is *example evidence*, not a certified cryptographic audit.
- Use deterministic seeds for non-security benchmarking where reproducibility matters. **Never** replace secure randomness with deterministic tutorial seeds in code presented as real cryptographic security.
- Respect notebook output size and Git history; put generated binaries or massive search data in approved external storage and commit only compact provenance/experiment notes.

## PR, testing and GitHub Actions budget

This public collection currently has no unified CI or root test suite. For an edited notebook, run its safe relevant cells in a temporary environment, check the mathematical invariant plus a targeted invalid case, and record the exact environment. Do not mark other notebooks as tested.

Documentation-only changes can use local link/Notebook JSON validation and `[skip ci]` only when no executable notebook behavior, dependency, security contract or workflow changed. A skipped check is not a pass. Never publish real keys, private data or exploit details in an issue/PR.

Every PR should state: the specific notebook and concept, corrected mathematical claim, reproducibility steps, positive and negative checks, source/standard edition assumptions, changed dependencies and what could not be verified.
