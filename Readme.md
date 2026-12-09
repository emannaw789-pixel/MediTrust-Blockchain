# MediTrust: Pharmaceutical Supply Chain Verification

## Overview
MediTrust is a blockchain-based prototype designed to track pharmaceutical batch provenance across supply chain participants (DRAP regulator, manufacturer, distributor, and pharmacy), flag repeated package scans, and enforce emergency batch recalls.

## Group Members
- **Eman Nawaz** – s2024332010 (Section D1)
- **Fatima Ismail** – s2024332006 (Section D1)
- **Shahla Munawar** – s2024332007 (Section D1)

## Key Features Implemented in `MediTrust.sol`
- **Role-Based Access Control (RBAC):** Restricts `assignRole` and `recallBatch` to the contract deployer (`regulator`), and restricts `registerBatch` to `Role.Manufacturer`.
- **Batch Registration (`registerBatch`):** Registers a unique batch ID and medicine name with initial `scanCount = 0` and `isRecalled = false`.
- **Custody Transfers (`transferCustody`):** Updates `currentOwner` and `stage` only when called by the current owner and when the batch is not recalled.
- **Package Verification & Duplicate Scan Alert (`verifyPackage`):** Increments `scanCount`, emits `PackageScanned`, and returns status or warning messages for genuine products, repeat scans (`scanCount > 1`), or recalled batches.
- **Emergency Batch Recall (`recallBatch`):** Sets `isRecalled = true`, blocking further custody transfers and triggering a recall alert during verification.

## Technologies & Dependencies
- **Smart Contract Language:** Solidity (`^0.8.20`)
- **Development & Testing Environment:** Remix IDE with local Remix VM (browser-based; no local Node.js or external packages required for this prototype)

## How to Run and Test in Remix IDE
1. Open Remix IDE in your browser and create or open `MediTrust.sol`.
2. In the **Solidity Compiler** tab, select compiler version `0.8.20` (or compatible `^0.8.20`) and compile `MediTrust.sol`.
3. In the **Deploy & Run Transactions** tab, select the local **Remix VM** environment and deploy `MediTrust` from the Regulator account.
4. Call `assignRole` from the Regulator account to assign role `1` (Manufacturer), `2` (Distributor), and `3` (Pharmacy) to test addresses.
5. Switch to the Manufacturer account and call `registerBatch` (for example, batch ID `101` and `"Panadol 500mg"`).
6. Call `transferCustody` from the current owner to transfer custody to the next stage (`2` for Distributor, `3` for Pharmacy).
7. Call `verifyPackage` on batch `101` once to see the genuine status, then call it again to see the repeat-scan warning.
8. Switch back to the Regulator account, call `recallBatch` on batch `101`, and verify that `transferCustody` reverts and `verifyPackage` reports the recall alert.

## Repository Contents
- `MediTrust.sol` — Solidity smart contract implementation
- `MediTrust_Phase2_Final_2.docx` (and/or exported `.pdf`) — Phase 2 technical report
- `README.md` — Project overview, setup, and run instructions
- `screenshots/` — Remix IDE compilation, execution, and test screenshots