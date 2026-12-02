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

The cryptographic core has recorded bounded synthetic validations through M7 on a separate development snapshot. The product interface and operational platform are being developed separately; an operational release is not yet approved.

The default `main` branch contains the earlier M1-M2.5 implementation. The later core evidence below references the [M1-M7 core snapshot](https://github.com/e-sall/KryptRoom/tree/aee3410aa4fdc1ef84a8aab3f0345112ddb4384f), not capabilities already integrated into `main`.

| Milestone | Validated scope | Evidence |
| --- | --- | --- |
| M1 | Exact two-party private set intersection cardinality | [Test](tests/integration/psi-cardinality.test.mjs) |
| M2 | Secret-shared private join using SecretFlow SPU | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/36731809790) |
| M2.5 | Encrypted local share persistence and restart continuity | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/38424886677) |
| M3 | Persistent private cohort analytics on synthetic fixtures | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/38841137327) |
| M4 | Bounded private neural network training and evaluation | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/38846097654) |
| M5 | Zero-knowledge proof of a bounded committed state-transition relation | [Validation run](https://github.com/e-sall/KryptRoom/actions/runs/38922127315) |
| M6 | Persistent FHE ciphertext addition and authorized reveal | [Linux CI](https://github.com/e-sall/KryptRoom/actions/runs/39155437292) |
| M7 | Finalized public-chain commitment inclusion on Base Sepolia | [Evidence-only recovery run](https://github.com/e-sall/KryptRoom/actions/runs/39381943437) |

The M5 proof does not prove numerical computation correctness, the M6 validation is limited to exact four-element ciphertext addition, and M7 verifies commitment inclusion rather than the underlying computation. These milestones are synthetic, bounded technical validations, not a production security audit.

## Implementation available on main

**Development prototype, not production-ready.** Current protocols target two non-colluding, semi-honest participants on trusted hosts. Authorized outputs such as cardinality are intentionally revealed. See the [threat model](THREAT_MODEL.md).

- **M1 - verified two-party PSI cardinality.** Two independent processes use OpenMined PSI 2.0.6, ECDH, and the exact `Raw` container. Both peers disable matched-identifier revelation. The synthetic fixture returns intersection cardinality `2`; the [integration test](tests/integration/psi-cardinality.test.mjs) checks the result and output.
- **M2 - verified private join inside SecretFlow SPU.** Two isolated containers execute **CHEETAH / FM128**. The match mask and masked feature grids remain secret-shared, identifiers are excluded from the handoff, and a second MPC call reconstructs only cardinality. [Recorded successful Linux run](https://github.com/e-sall/KryptRoom/actions/runs/36731809790).
- **M2.5 - verified persistent encrypted RoomState.** Immutable `RoomState`, `ArtifactRef`, `StateTransition`, `StatePolicy`, `CryptoContext`, and `StateCommitment` contracts bind native SPU shares to their cryptographic context. Each KryptNode encrypts its local persisted shares with AES-256-GCM under a node-local key. In the [successful Linux CI run](https://github.com/e-sall/KryptRoom/actions/runs/38424886677), both nodes created S1, terminated, restarted without source CSV mounts, reloaded the encrypted secret state, and returned the authorized synthetic aggregate `68` through CHEETAH/FM128 without materializing a plaintext joined dataset.

These results establish behavior for the tested fixtures and stated threat model, not an independent security audit or a performance benchmark.

## Hero use case: cancer-research collaboration

Lab A holds genomic features; Lab B holds clinical treatment-response information for an overlapping population. Each lab wants to study the overlap without handing patient identifiers or raw records to the other lab or a central operator.

The repository uses only small synthetic fixtures. M1 privately counts the overlap. M2 independently compares identifiers inside MPC and creates a secret-shared join; M1 does not export hidden matches into M2. The persistence layer is intended to keep that join available for later authorized computations.

```text
Private Matching → Private Join → Persistent Encrypted State → Private Analytics → Private ML → Proof → Audit
M1 verified        M2 verified    M2.5 verified                  M3 on core branch  Later core   Later core  Later core
```

The M2.5 aggregate is a narrow continuity test, not the general M3 analytics API. No real patient data or clinical claims are included. ML, FHE, bounded proof and chain-anchor experiments are not part of this main-branch demo.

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

## Security model

The protocols assume participants follow the reviewed code. Matched identifiers are disclosed to neither participant by the authorized interfaces; future identifier disclosure requires explicit opt-in. Cardinality and other explicitly authorized aggregates can still reveal information through small or repeated queries. Public capacities, tensor shapes, and protocol traffic also disclose metadata.

Peer authentication, malicious security, host compromise resistance, signed state commitments, production key custody, anti-rollback, and distributed recovery are not implemented. The demos have no production deployment approval or independent security audit and must not be used with real medical or regulated data. See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md).

## Roadmap and repository guide

This branch retains the original M1-M2.5 implementation and its historical [roadmap](docs/ROADMAP.md) and [milestone checklist](TODO.md). For the later bounded M3-M7 implementation and technical documentation, refer to the pinned core snapshot above. Operational product development is separate from those cryptographic validations.

- `nodes/krypt-node/`: participant PSI processes and local input boundary.
- `engines/mpc/`: verified SPU join and persistent encrypted RoomState implementation.
- `packages/manifests/`: job, policy, and RoomState schemas.
- `demos/cancer-collaboration/`: synthetic fixtures and manifests.
- `tests/` and `.github/workflows/`: integration, privacy, and reproducibility checks.
- `services/`, `apps/`, `chain/`, and FHE/ZK engine directories: future component placeholders.

[Project context](PROJECT_CONTEXT.md) preserves technical direction. [CONTRIBUTING.md](CONTRIBUTING.md) describes the review and evidence expectations.

## License status

No project license has been selected. Public visibility does not by itself grant a general reuse license; dependency licenses remain their own. A license decision will be made explicitly before encouraging downstream adoption.

