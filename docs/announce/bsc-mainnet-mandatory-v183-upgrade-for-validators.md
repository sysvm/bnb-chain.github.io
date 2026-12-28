---
title: "BSC Mainnet Mandatory v1.8.3 Upgrade for Validators"
---

<!-- SuperIntern keeps this page up to date automatically. To change an announcement, edit it in the SuperIntern review queue — edits made directly to this file are replaced on the next update. -->

# BSC Mainnet Mandatory v1.8.3 Upgrade for Validators

**Client:** BSC (geth) · **Version:** v1.8.3 · **Type:** Release · **Mandatory upgrade**

- Released: **2026-12-28 08:19 UTC**
- [Release notes](https://github.com/bnb-chain/bsc/releases/tag/v1.8.3)

This is a mandatory upgrade for BSC Mainnet validators. 

### Upgrade Steps
1. Upgrade **MEV Sentry to v1.9.0** before upgrading **BSC Geth to v1.8.3**.
2. Configure an admission mode in `config.toml` before restarting Geth. If no mode is selected, Geth will fail to start.

### Admission Modes

#### Local Admission
Set `ContractAddress` under `[Eth.Miner.Mev.BuilderRegistry]` to `0xeE66031cD2E7E2c22C7beA0C67f5C2504e6CDe4b`. 
In this mode, the validator syncs the builder key allowlist directly from the on-chain registry and independently verifies each builder’s key, regardless of whether the MEV Sentry has verified it. Confirm the initial allowlist sync after restart.

#### Delegated Admission
Set `DelegateAdmissionToSentry = true` under `[Eth.Miner.Mev]`. 
In this mode, MEV Sentry checks builder keys before forwarding bids. Ensure only trusted sentries can access the validator’s MEV JSON-RPC and gRPC endpoints.

### Release Links
- BSC Geth v1.8.3: https://github.com/bnb-chain/bsc/releases/tag/v1.8.3
- MEV Sentry v1.9.0: https://github.com/bnb-chain/bsc-mev-sentry/releases/tag/v1.9.0
