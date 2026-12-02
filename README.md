# KryptRoom

**Compute together. Reveal nothing.**

KryptRoom is building the next generation of private data collaboration.

Our mission is to enable organizations to collaborate on sensitive data without exposing it or surrendering control over it. From healthcare and financial services to enterprise applications, we envision a world where privacy is no longer a barrier to collaboration and innovation.

Powered by advanced cryptography, KryptRoom is designed to make private data collaboration **persistent, reusable and verifiable**.

[Explore KryptRoom](https://kryptroom.com/) · [Interactive showcase](https://kryptroom.com/demo/) · [Technical guides](https://kryptroom.com/resources/) · [LinkedIn](https://www.linkedin.com/company/kryptroom/)

## Why KryptRoom

Organizations often need insights from each other's data, but sharing raw records can introduce privacy, security and governance risks.

- **Healthcare:** collaborate on research without exchanging patient records.
- **Financial services:** investigate shared risks without disclosing underlying customer information.
- **Enterprise:** compute across independent environments while retaining control over source data.

These are intended use cases, not claims of live customer deployments.

KryptRoom's architecture uses organization-owned KryptNodes, protected computation, persistent RoomStates and separately authorized disclosure. Unlike a one-off computation, a protected state is intended to remain available for subsequent authorized work.

## Product and development status

KryptRoom is software in development. The public website provides an interactive, synthetic showcase and six technical guides. It is not a commercially deployed private-computation service.

The cryptographic core has recorded bounded synthetic validations through M7. The product interface and operational platform are being developed separately; an operational release is not yet approved.

The cryptographic implementation in this candidate derives from the [M1-M7 core snapshot](https://github.com/e-sall/KryptRoom/tree/090f65eed8a96dc90f24ec7531b01be555542e31). The evidence links below refer to historical successful runs for their respective bounded fixtures, not a new validation run of this integration commit. The frozen core was accepted with recorded debt; the M3 teardown-race correction is included. A scoped root dependency remediation from PR #21 is included in this candidate, pending fresh validation on its exact tree.

| Milestone | Validated scope | Evidence |
| --- | --- | --- |
| M1 | Exact two-party private set intersection cardinality | [Test](tests/integration/psi-cardinality.test.mjs) |
| M2 | Secret-shared private join using SecretFlow SPU | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/36731809790) |
| M2.5 | Encrypted local share persistence and restart continuity | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/38424886677) |
| M3 | Persistent private cohort analytics on synthetic fixtures | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/38841137327) |
| M4 | Bounded private neural network training and evaluation | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/38846097654) |
| M5 | Zero-knowledge proof of a bounded committed state-transition relation | [Core freeze refresh](https://github.com/e-sall/KryptRoom/actions/runs/39386568672) |
| M6 | Persistent FHE ciphertext addition and authorized reveal | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/39155437292) |
| M7 | Finalized public-chain commitment inclusion on Base Sepolia | [Evidence-only recovery run](https://github.com/e-sall/KryptRoom/actions/runs/39381943437) |

The M5 proof does not prove numerical computation correctness, the M6 validation is limited to exact four-element ciphertext addition, and M7 verifies commitment inclusion rather than the underlying computation. These milestones are synthetic, bounded technical validations, not a production security audit.

## Cryptographic core: validated scope

- **M1 - verified two-party PSI cardinality.** Two independent processes use OpenMined PSI 2.0.6, ECDH, and the exact `Raw` container. Both peers disable matched-identifier revelation. The synthetic fixture returns intersection cardinality `2`; the [integration test](tests/integration/psi-cardinality.test.mjs) checks the result and output.
- **M2 - verified private join inside SecretFlow SPU.** Two isolated containers execute **CHEETAH / FM128**. The match mask and masked feature grids remain secret-shared, identifiers are excluded from the handoff, and a second MPC call reconstructs only cardinality. [Recorded successful Linux run](https://github.com/e-sall/KryptRoom/actions/runs/36731809790).
- **M2.5 - verified persistent encrypted RoomState.** Immutable `RoomState`, `ArtifactRef`, `StateTransition`, `StatePolicy`, `CryptoContext`, and `StateCommitment` contracts bind native SPU shares to their cryptographic context. Each KryptNode encrypts its local persisted shares with AES-256-GCM under a node-local key. In the [successful Linux CI run](https://github.com/e-sall/KryptRoom/actions/runs/38424886677), both nodes created S1, terminated, restarted without source CSV mounts, reloaded the encrypted secret state, and returned the authorized synthetic aggregate `68` through CHEETAH/FM128 without materializing a plaintext joined dataset.

These results establish behavior for the tested fixtures and stated threat model, not an independent security audit or a performance benchmark.

**M3 - verified Persistent Private Cohort Analytics.** M3 consumes S1's encrypted local SPU shares, executes COUNT, SUM, MEAN, or cross-party CROSS_MEAN, and persists secret scalar artifacts into a new S2. Computation and scalar disclosure have separate policy gates. The [successful Linux CI gate](https://github.com/e-sall/KryptRoom/actions/runs/38841137327) restarted twice, revealed only authorized `mean-a`, and rejected CROSS_MEAN before reconstruction; a separate explicitly authorized synthetic correctness case verified all six scalar outputs. See [the M3 design and validation guide](docs/PRIVATE_ANALYTICS.md).

**M4 - verified Persistent Private Neural Network.** M4 adds a fixed direct-JAX Dense 1→2→1 square-activation network over S1, persists its four secret parameter tensors as S3, and evaluates the reloaded model with S1 through an exact two-parent transition into secret MSE state S4. The [authoritative Linux run](https://github.com/e-sall/KryptRoom/actions/runs/38846097654) passed with MSE below 0.02 and no training value or model parameter reveal. See [the bounded M4 design and evidence](docs/PRIVATE_NN.md).

**M5 - VERIFIED committed state-transition proof.** [Core freeze acceptance refresh](https://github.com/e-sall/KryptRoom/actions/runs/39386568672) generated and independently verified a real SP1 6.9.0 CPU Groth16 proof, exercised the invalid-relation and public-tampering negatives, deleted the witness, and passed the no-secret-payload/leakage checks. The refresh followed changes to committed public values. The historical run is recorded, but its proof artifact is no longer listed by GitHub; this is not a new acceptance result for this candidate. See [the M5 validation report](docs/M5_VALIDATION.md).

**M6 - verified persistent FHE state transition.** M6 persists two exact OpenFHE BGV-RNS ciphertext vectors as `S5_fhe_inputs`, reloads them in a secret-key-free evaluator, applies exactly one `EvalAdd`, and persists the child ciphertext as `S6_fhe_sum`. Lab A alone owns the private key; computation and the later Lab A/Lab B reveal are separate authorizations. The [authoritative Linux run](https://github.com/e-sall/KryptRoom/actions/runs/39155437292) reloaded real ciphertexts, produced `[16, 22, 26, 34]`, rejected unauthorized operations/reveals and tampering, and passed without persisting plaintext intermediates or placing the private key in the Control Plane. See [the M6 design, evidence, and limitations](docs/FHE_STATE_TRANSITION.md).

**M7 - verified public-chain anchor.** M7 adds a
stateless event-only Solidity contract, exact domain-separated commitments,
immutable off-chain inclusion records, Base `safe`/`finalized` and reorg checks,
and a standalone three-layer verifier. The only KryptRoom value published
on-chain is `bytes32 AnchorCommitment`; state/proof material remains off-chain.
The authoritative Base Sepolia V1 contract is deployed and its transaction,
canonical block, and exact runtime are validated. The exact state-only
acceptance anchor is the sole canonical matching event. The
[evidence-only recovery run](https://github.com/e-sall/KryptRoom/actions/runs/39381943437)
reused that transaction without broadcasting, reached Base `finalized`, passed
independent verification, and uploaded the authoritative public package. GitHub no longer lists that artifact for download. See
[the M7 protocol and limits](docs/PUBLIC_CHAIN_ANCHOR.md).

## Hero use case: cancer-research collaboration

KryptRoom can generate an independently verifiable zero-knowledge proof that a
committed model-evaluation state transition is consistent with its committed
lineage, artifact bindings, authorization policy, cryptographic context, and
child-state commitment without exposing the underlying collaborative data.

The M5 proof does not prove correctness of the underlying SecretFlow/CHEETAH
computation or the numerical evaluation result. It does not establish participant
cryptographic approval/signatures or malicious security. See
[scope and validation](docs/STATE_PROOF.md).

Lab A holds genomic features; Lab B holds clinical treatment-response information for an overlapping population. Each lab wants to study the overlap without handing patient identifiers or raw records to the other lab or a central operator.

The repository uses only small synthetic fixtures. M1 privately counts the overlap. M2 independently compares identifiers inside MPC and creates a secret-shared join; M1 does not export hidden matches into M2. The persistence layer is intended to keep that join available for later authorized computations.

```text
Private Matching → Private Join → Persistent State → Analytics / ML → Proof → FHE Transition → Public Anchor
M1 verified        M2 verified    M2.5 verified       M3/M4 verified    M5 verified   M6 verified       M7 verified
```

The M2.5 aggregate is a narrow continuity test, not the general M3 analytics API. M4 is runtime-verified only for one deterministic bounded synthetic training/evaluation fixture. M5 is verified only for its bounded committed metadata relation and does not prove the SecretFlow/CHEETAH or numerical computation. M6 is runtime-verified only for exact four-element BGV ciphertext addition. M7 verifies one finalized public-chain commitment inclusion; it does not prove any underlying computation. No real patient data, biomedical performance claim, arbitrary FHE analytics, or ZK proof of FHE arithmetic is included.

## Architecture

```mermaid
flowchart LR
  subgraph A[Lab A KryptNode]
    DA[Local raw data]
    RA[PSI peer / SPU party A]
    EA[Local encrypted share artifacts - M2.5 verified]
    DA --> RA
    RA --> EA
  end
  subgraph B[Lab B KryptNode]
    DB[Local raw data]
    RB[PSI peer / SPU party B]
    EB[Local encrypted share artifacts - M2.5 verified]
    DB --> RB
    RB --> EB
  end
  RA <-->|PSI or MPC / SPU protocol traffic| RB
  EA -. public artifact references .-> S[RoomState / StateTransition - M2.5 verified]
  EB -. public artifact references .-> S
  S -. metadata only .-> CP[Control Plane - planned, absent from demos]
```

Raw data is read locally by its owner. The M2 handoff stays secret-shared across both nodes; the M2.5 code additionally encrypts each persisted local share at rest. Public state metadata describes policy, parentage, crypto context, and ciphertext commitments. The Control Plane is a future metadata coordinator and receives no raw datasets in the current demos because it is absent from their data path.

The fixed-shape join takes O(n×m) work and targets small, public capacities. AES-GCM at-rest encryption is separate from MPC confidentiality. State commitments are unsigned SHA-256 hashes, not proofs or signatures. Details: [architecture](ARCHITECTURE.md), [decisions](docs/DECISIONS.md), [runtime notes](engines/mpc/README.md).

## Run the synthetic demos

Use Node.js 22 (the CI version) and npm for PSI and the local test suite:

```bash
npm ci --ignore-scripts
npm test
npm run demo:psi
```

The PSI package includes precompiled WebAssembly. `--ignore-scripts` avoids an unnecessary dependency installer; it does not replace the cryptographic runtime.

M2 requires Linux containers and Docker Compose:

```bash
docker compose -f compose.private-join.yml up --abort-on-container-failure
docker compose -f compose.private-join.yml down
```

SecretFlow 1.14.0b0 is pinned by immutable image digest. The reviewed runtime uses its no-Ray production scheduler with CHEETAH/FM128. Its Python environment remains inside the container.

To exercise the verified M2.5 acceptance path:

```bash
docker compose -f compose.persistent-state.yml -f compose.persistent-state.persist.yml up --abort-on-container-failure
docker compose -f compose.persistent-state.yml -f compose.persistent-state.persist.yml down
docker compose -f compose.persistent-state.yml up --abort-on-container-failure
docker compose -f compose.persistent-state.yml down
```

The expected post-restart aggregate is `68`. The second phase has no source CSV mounts. State lives under ignored `.runtime/persistent-state/`; existing S1 files cannot be overwritten through the storage API. Keep these files and their keys private. Losing a node's key/share makes this demo state unrecoverable; there is no automated recovery procedure.

M6 uses the official Ubuntu 24.04 OpenFHE Python wheel and therefore runs on
Linux with Python 3.12. Its authoritative command is:

```bash
python -m pip install -r tests/fhe_state_transition/requirements.txt
python -m pip install --require-hashes -r tests/fhe_state_transition/requirements-openfhe.txt
python tests/fhe_state_transition/run_integration.py
```

The test creates all keys and ciphertexts in a temporary ignored directory and
uploads none of them. It must not be run with production participant data or
production keys.

M7 contract and off-chain checks are local and do not need a wallet:

```bash
cd chain/contracts
forge fmt --check
forge build --sizes
forge test -vvv
cd ../..
python -m pip install -r tests/chain_anchor/requirements.txt
python -m unittest discover -s tests/chain_anchor -p 'test_*.py' -v
python tests/chain_anchor/generate_vectors.py
git diff --exit-code -- tests/chain_anchor/fixtures
```

The manual live-acceptance workflow is intentionally gated by the protected
`base-sepolia-m7` environment. Recovery must use
`resume_existing_deployment` with the documented authoritative address and
transaction; that path validates them and cannot invoke `forge create`.
`resume_existing_anchor` additionally binds one exact existing anchor
transaction/log, cannot broadcast, and resumes only canonical validation,
finality, verification, and public artifact construction. Local success and
deployment existence alone are not completed anchor verification.

## Security model

**Development prototype, not production-ready.** Current protocols target two non-colluding, semi-honest participants on trusted hosts. The tagline expresses the privacy goal: authorized outputs such as cardinality are intentionally revealed.

The protocols assume participants follow the reviewed code. Matched identifiers are disclosed to neither participant by the authorized interfaces; future identifier disclosure requires explicit opt-in. Cardinality and other explicitly authorized aggregates can still reveal information through small or repeated queries. Public capacities, tensor shapes, and protocol traffic also disclose metadata.

Peer authentication, malicious security, host compromise resistance, signed state commitments, production key custody, anti-rollback, and distributed recovery are not implemented. The demos have no production deployment approval or independent security audit and must not be used with real medical or regulated data. See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md).

## Roadmap and repository guide

M3 analytics, M4 persistent private NN training/evaluation, the bounded M5 committed state-transition proof, and M6's narrow FHE transition are verified on their synthetic fixtures. M7's authoritative contract and sole canonical acceptance event are finalized and independently verified; its historical evidence package was uploaded to the authoritative workflow run, but is no longer listed for download. The operational product is developed separately; it is not included in this core snapshot and no operational release is approved. See the [ordered roadmap](docs/ROADMAP.md) and [milestone checklist](TODO.md).

- `nodes/krypt-node/`: participant PSI processes and local input boundary.
- `engines/mpc/`: verified SPU join and persistent encrypted RoomState implementation.
- `packages/manifests/`: job, policy, and RoomState schemas.
- `demos/cancer-collaboration/`: synthetic fixtures and manifests.
- `tests/` and `.github/workflows/`: integration, privacy, and reproducibility checks.
- `engines/fhe/`: bounded M6 OpenFHE state-transition adapter and reveal boundary.
- `engines/zk/`: verified bounded M5 SP1 6.9.0 CPU Groth16 metadata-proof implementation.
- `chain/`: M7 Foundry contract and deployment/evidence-recovery/recording helpers; the authoritative finalized artifact package was uploaded historically and is no longer listed for download.
- `services/` and `apps/`: future component placeholders.

[Project context](PROJECT_CONTEXT.md) preserves technical direction. [CONTRIBUTING.md](CONTRIBUTING.md) describes the review and evidence expectations.

## License status

No project license has been selected. Public visibility does not by itself grant a general reuse license; dependency licenses remain their own. A license decision will be made explicitly before encouraging downstream adoption.

