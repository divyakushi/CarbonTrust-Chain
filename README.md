CarbonTrust-Chain

This repository contains the code for the paper "CarbonTrust-Chain: AI-driven, blockchain-anchored Scope 3 GHG data exchange for low-carbon supply chains", submitted to the Journal of Intelligent Computing System (JICS).

CarbonTrust-Chain combines two machine-learning components with a permissioned EVM ledger. A physics-informed gradient-boosting model (PI-GBM) estimates emissions for suppliers that do not report. A hybrid auditor flags misreported supplier records. A linear-programming optimiser then turns verified emission intensities into low-carbon sourcing decisions. Records are anchored on chain in Merkle batches, and the CarbonLedger smart contract blocks any allocation of a record beyond 100 %.

The repository includes the synthetic benchmark generator (600 suppliers, 14,400 supplier-month records), the model and auditing code, the Solidity contract, and the scripts that reproduce all results in the paper using seeds 42, 7, 123, 2027 and 99.
