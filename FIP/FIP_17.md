---
nav_order: 10017
title: FIP.17
---

# FIP.17: Introduce Flare Confidential Compute

| Type               | Flare Improvement Proposal |
| :----------------- | :------------------------- |
| Author             | Flare Foundation           |
| Created            | 23-Nov-2026                |
| Document Status    | Draft                      |
| Majority Condition | 50% (required)             |

## 1. Brief Description

This proposal releases Flare Confidential Compute (FCC) on Flare mainnet, following its introduction on Songbird under [STP.13](https://proposals.flare.network/STP/STP_13.html).
FCC gives smart contracts on-chain access to Trusted Execution Environments (TEEs), cloud-based confidential VMs that attest to their code and state.
TEEs execute approved code and return signed results once a weighted majority of infrastructure providers has relayed an instruction.

The Flare release differs from the Songbird release in the following ways:

* The FCC smart contracts have been audited by Zellic.
* Infrastructure providers already run the system on Songbird and will receive a setup guide for the Flare deployment.
* The deployment covers the core FCC contracts, the FDC-V2 with the `TeeAvailabilityCheck` attestation type, and VRF support.
* Initially, new extensions can only be deployed via approval by the Flare Foundation, which will add the first extensions and, after an observation period, enable permissionless deployment.
* FCC participation is added to the [minimal conditions](https://proposals.flare.network/FIP/FIP_10.html) once adoption justifies it.
* All OP command fees are split between infrastructure providers and the [Flare Income Reinvestment Entity (FIRE)](https://proposals.flare.network/FIP/FIP_16.html#45-flare-income-reinvestment-entity), as set out in [FIP.16](https://proposals.flare.network/FIP/FIP_16.html#43-flare-confidential-compute).

### 1.1 Motivation

[STP.13](https://proposals.flare.network/STP/STP_13.html), accepted in July 2026, brought FCC to Songbird, where testing has gone well.
Beyond the system extension, Songbird hosts the first custom FCC extension: a [proof-of-reserves feed](https://forum.flare.network/t/add-usdx-proof-of-reserves-feed-to-ftso-on-songbird/590) for USDX, Hex Trust's USD stablecoin used as FAssets collateral, which computes the ratio of USDX reserves to supply inside TEEs and publishes it to the [FTSO](https://dev.flare.network/ftso/overview) as a [custom feed](https://proposals.flare.network/STP/STP_10.html).
The Songbird release was deployed without a final audit.
That audit, alongside initial testing of the stability and security of the protocol, is now complete, so FCC can move to Flare.

The mainnet deployment also follows through on [FIP.16](https://proposals.flare.network/FIP/FIP_16.html#43-flare-confidential-compute), which already counts FCC fees as a network revenue source.
Releasing FCC on Flare activates that revenue, and gives FAssets and other protocols a shared, audited execution layer to build on.

## 2. Technical Description

### 2.1 Overview

FCC is deployed on Flare with the architecture described in [STP.13](https://proposals.flare.network/STP/STP_13.html#2-technical-description), organized around three main components:

* Smart contracts on Flare govern TEE machine registration, receive user instructions, and handle verification of results.
* Infrastructure providers operate the off-chain infrastructure that relays signed instructions from Flare to the TEE machines, which execute an instruction only once a weighted majority of providers has relayed it.
* TEE machines execute the code of FCC extensions inside confidential virtual machines and return signed results.

**Extensions.** An FCC extension combines a smart contract on Flare, a list of supported code versions, and a dedicated set of TEE machines that execute the code.
The system extension ships with FCC and is managed by governance; any further extension, known as a custom extension, can initially only be deployed via approval by the Flare Foundation (see [Section 2.6](#26-extension-deployment)).
Each instruction names an OP type, identifying the application, and an OP command, the specific action requested; instructions are routed by OP type to the extension that handles them.

### 2.2 Scope of the Flare Deployment

The Flare deployment comprises the following components; the FCC smart contracts and the FDC-V2 are described in more detail in [STP.13](https://proposals.flare.network/STP/STP_13.html#21-overview):

* The FCC smart contract system, centered on the `FlareTeeManager` contract, and the system extension.
* The FDC-V2, an upgrade of the [Flare Data Connector](https://proposals.flare.network/FIP/FIP_12.html) that handles each attestation request individually instead of in voting rounds.
  It launches with the `TeeAvailabilityCheck` attestation type, which proves that a registered TEE machine is reachable, runs approved code and follows the current signing policy.
* Verifiable random function (VRF) support, with which TEE machines generate random numbers whose proofs are verified on-chain.

Further FDC-V2 attestation types will be added through the process for new FDC attestation types established in [FIP.12 Section 2.1.1](https://proposals.flare.network/FIP/FIP_12.html#211-process-to-add-new-attestation-types), which requires approval by the [Management Group](https://proposals.flare.network/FIP/FIP_2.html).

### 2.3 Fees

Every instruction sent to FCC is charged a fee per OP command, covering request, setup and maintenance instructions.
The fees at launch are set as follows:

| OP Command | Fee (`FLR`) |
| :--- | :--- |
| Key generation (`F_WALLET KEY_GENERATE`) | 10 |
| Direct key backup (`F_WALLET KEY_DIRECT_BACKUP`) | 10 |
| Direct key restore (`F_WALLET KEY_DIRECT_RESTORE`) | 10 |
| Key restore by data providers and key admins (`F_WALLET KEY_DATA_PROVIDER_RESTORE`) | 500 |
| Any other OP command (default fee) | 5 |

FDC-V2 attestation requests are charged in two parts: a fee per attestation type, set at 10 `FLR` for `TeeAvailabilityCheck`, and the default fee of 5 `FLR` for each TEE machine that the request is sent to as an `F_FDC2 PROVE` instruction.
For example, a `TeeAvailabilityCheck` request sent to one TEE machine costs 15 `FLR`, and one sent to three TEE machines costs 25 `FLR`.

All OP command fees are split between infrastructure providers and FIRE, in line with [FIP.16 Section 4.3](https://proposals.flare.network/FIP/FIP_16.html#43-flare-confidential-compute).
No fees go to a [participation pool](https://proposals.flare.network/STP/STP_13.html#25-participation-pool), as they did on Songbird.

The split initially follows FDC request fees under [FIP.16 Section 4.1](https://proposals.flare.network/FIP/FIP_16.html#41-fdc-data-request-fees): 10% goes to infrastructure providers and 90% goes to FIRE.
As for FDC fees under [FIP.16](https://proposals.flare.network/FIP/FIP_16.html#41-fdc-data-request-fees), Flare Governance will monitor the impact of these fees and may propose changes to the fee levels or the split, which are voted on by the [Management Group](https://proposals.flare.network/FIP/FIP_2.html) in accordance with the methodology established in [FIP.11](https://proposals.flare.network/FIP/FIP_11.html#3-voting-methodology-for-future-parameter-optimizations) and [FIP.14](https://proposals.flare.network/FIP/FIP_14.html#32-attestation-fee-structure).

### 2.4 Rewards

At launch, FCC participants are rewarded from the infrastructure provider share of OP command fees ([Section 2.3](#23-fees)).
Rewards are distributed according to participation, through each eligible provider's validator node to the provider and its stakers; `WFLR` delegations are not rewarded.
To be eligible, a provider must meet the minimal conditions and the FCC participation threshold described in [Section 2.5](#25-minimal-conditions).
Rewarding will expand as later protocols are released on FCC; the reward changes for each protocol will be specified with that protocol's release.

### 2.5 Minimal Conditions

To be eligible for FCC rewards, a provider must initially reach an FCC participation of at least 60% in each reward epoch.
This threshold is expected to increase over time and may be applied to aggregate participation or separately per OP command and per FDC-V2 attestation type.
Participation monitoring by the providers themselves is planned.

FCC participation will be added to the minimal conditions defined in [FIP.10](https://proposals.flare.network/FIP/FIP_10.html) once FCC adoption on Flare justifies it.

The Flare Foundation will monitor FCC participation, adjust the threshold within these bounds, and set the measurement method and the adoption trigger.
These parameters and any later changes to them will be communicated to providers in a timely manner and are subject to a vote of the [Management Group](https://proposals.flare.network/FIP/FIP_2.html) under the rejection-based methodology established in [FIP.11](https://proposals.flare.network/FIP/FIP_11.html#3-voting-methodology-for-future-parameter-optimizations).

### 2.6 Extension Deployment

Initially, extensions are deployed through an approval step only: a proposed extension (its contract, supported code versions and TEE set) cannot become active until the Flare Foundation approves it.
The Flare Foundation will add the first extensions in this way and, after an observation period, enable permissionless extension deployment.

## 3. Link to Code Repositories and Contracts

* [Smart contracts](https://github.com/flare-foundation/flare-smart-contracts-v2): paths `contracts/tee/` and `contracts/fdc2/`.
* [FCC specification](https://github.com/flare-foundation/flare-specs): path `src/FCC/`.
* [FCC node](https://github.com/flare-foundation/fcc-node).
* [FCC proxy](https://github.com/flare-foundation/fcc-proxy).
* [Relay client](https://github.com/flare-foundation/fcc-relay-client).
* [FDC-V2 verifier API](https://github.com/flare-foundation/go-verifier-api).
* [Shared libraries](https://github.com/flare-foundation/go-flare-common): TEE packages under `pkg/tee/`.

Flare contract addresses will be added on deployment.

## 4. Auditing

The FCC smart contracts have been audited by Zellic: [FSP diff - FCC Smart Contract Security Assessment](https://dev.flare.network/assets/files/2026-07_Zellic_Flare_FSP-Diff-FCC-615ae477f76e345340581c773dff57a8.pdf), dated 31-Jul-2026.
The review found no critical or high-severity issues, and all six findings (3 medium, 2 low, 1 informational) have fixes.
This replaces the [interim-audit arrangement](https://proposals.flare.network/STP/STP_13.html#4-auditing) used on Songbird.

## 5. Proposed Implementation Schedule

Following acceptance, FCC is deployed on Flare and protocols can start using it.
The infrastructure provider setup guide is published at the latest when voting starts; building on the existing Songbird setup, it walks providers through deploying the relay client and the FDC-V2 verifier servers, and publishing their endpoints so the network can reach them.
FCC participation is added to the minimal conditions at a later date, once adoption justifies it.

## 6. Voting Details

To pass, the proposal requires a simple majority of votes in favor of it.

## 7. Deadline for Voting

* **Notice period**: 24-Nov-2026 to 30-Nov-2026
* **Voting period**: 01-Dec-2026 to 07-Dec-2026
