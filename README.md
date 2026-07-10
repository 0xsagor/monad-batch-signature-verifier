# Monad High-Velocity Batch Signature Verifier

In traditional, single-threaded EVM nodes, verifying transaction signatures is a repetitive computational hurdle. As transaction density surges during peak network usage, the cryptographic overhead of validating ECDSA inputs (like `ecrecover`) on incoming transaction streams can delay execution pipes, creating a processing backlog.

**Monad** resolves this layout bottleneck at the consensus-to-execution handover boundary. This repository implements an advanced reference framework for a **Batch Signature Verifier**. By decoupling cryptographic verification from the state-mutation thread and utilizing multi-threaded worker layouts, this engine validates batches of transaction authorizations concurrently, accelerating mempool throughput.

## Engine Topology
* **Decoupled Verification Track:** Offloads signature validation routines to parallel processor threads before feeding clean payloads into the execution engine.
* **Vectorized Batching Layout:** Groups inbound wallet payloads into structural micro-batches to maximize CPU hardware vector instructions.

## Quick Start
1. Install project dependencies: `npm install`
2. Configure worker thread parameters inside `.env`.
3. Launch the parallelized batch verification harness: `node runBatchVerifier.js`
