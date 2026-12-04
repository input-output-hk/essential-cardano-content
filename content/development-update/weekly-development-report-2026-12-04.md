---
title: Weekly development report as of 2026-12-04
slug: weekly-development-report-2026-12-04
tags:
  - Cardano
  - Weekly development updates
url: ""
image: https://ucarecdn.com/83f0ba58-ade3-4632-8c3e-c94438d04d64/
image_text: Weekly development report graphic as of 2026-12-04
---

## **CORE TECHNOLOGY**

Over the past two weeks, the **consensus** team added Leios changes to its main development branch. Nodes can fetch endorser blocks from peers, reuse transactions they already hold, and apply transactions from certified endorser blocks to the ledger.

On a 12-node test network, the 99th-percentile time for a block producer to fetch all transactions in an endorser block fell from 1.68 to 0.36 seconds. The team also released the ouroboros-consensus 5.5.0.0 package and reduced memory use when the node writes ledger snapshots.

See [this update](https://updates.cardano.intersectmbo.org/2026-12-01-consensus/) for more details.

## **SMART CONTRACTS**

The **Plutus** team released version 1.73.0.0, ready for integration into Cardano node 12. The team also added a tool that generates repeatable test cases with expected results and execution budgets, so developers can check that different implementations agree.

The team defined arrays, byte strings, Data, and Value in Agda. The new byte string and Value definitions are not yet part of the Agda evaluator. The uplc command-line tool can now suggest optimizations that need a developer's review before they are applied.

See [this update](https://updates.cardano.intersectmbo.org/2026-12-02-plutus-core/) for more details.

## **SCALING**

The **Hydra** team merged a refactor of the Head logic. The rules for snapshots, deposits, and withdrawals can now be tested separately from the code that runs them. The team also merged a guide tested on Preview and a status command that shows chain sync, Head state, balances, and pending deposits.

See [this update](https://cardano-scaling.github.io/hydra-updates/updates/2026-w48/) for more details.

## **HIGH ASSURANCE**

The **High Assurance** team integrated a [prototype for running UAL properties from VS Code](https://github.com/input-output-hk/blaster-extension/pull/126) into the extension’s discovery branch. It runs Cardano Blaster on selected properties and shows the verdict in the editor. The team also merged [typed list and array support](https://github.com/input-output-hk/PlutusCoreBlaster/pull/102) and [builtin argument checks](https://github.com/input-output-hk/PlutusCoreBlaster/pull/95), bringing the Lean evaluator closer to Plutus 1.64. On proof reconstruction, [Two PRs](https://github.com/input-output-hk/Lean-blaster/pull/529) add 104 optimizer cases configured to check reconstructed proofs and are in review, alongside [an extension for user-defined optimization rules](https://github.com/input-output-hk/Lean-blaster/pull/472). 

## **RESEARCH**

The **research** team is preparing to attend Asiacrypt 2026 in Hong Kong where several papers will be presented, namely:

*   [A Tight Analysis of GHOST Consistency](https://www.iog.io/papers/a-tight-analysis-of-ghost-consistency)
    
*   [Crossing with Confidence: Formal Analysis and Model Checking of Blockchain Bridges](https://www.iog.io/papers/crossing-with-confidence-formal-analysis-and-model-checking-of-blockchain-bridges)
    
*   [Proactive Secret Sharing without Erasures](https://www.iog.io/papers/proactive-secret-sharing-without-erasures)
    

  
They have also published an [explainer](https://www.iog.io/api/research/pdf/explainer/ZE7Q2A2J?_gl=1*1hoebsy*_up*MQ..*_ga*MTEzODgzMzg0OC4xNzk2MDYxNTQx*_ga_KJKXMPL63Y*czE3OTYwNjE1NDEkbzEkZzAkdDE3OTYwNjE1NDEkajYwJGwwJGgw) for the Ouroboros Peras paper entitled _‘_[Adaptively Secure Fast Settlement with Dynamic Participation and Self-Healing](https://www.iog.io/papers/adaptively-secure-fast-settlement-with-dynamic-participation-and-self-healing)_’_.
