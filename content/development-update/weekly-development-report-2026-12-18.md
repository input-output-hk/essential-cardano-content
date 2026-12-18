---
title: Weekly development report as of 2026-12-18
slug: weekly-development-report-2026-12-18
tags:
  - Cardano
  - Weekly development updates
url: ""
image: https://ucarecdn.com/f0c830e0-4b78-4093-93b8-408b4f31c9d3/
image_text: Weekly development report as of December 18, 2026
---

## **CORE TECHNOLOGY**

The ledger team merged the rule Dijkstra will use to transition from the previous era.

See [this update](https://updates.cardano.intersectmbo.org/2026-12-16-ledger/) for more details.

The consensus team can now trace a Leios endorser block from creation to certification in development builds. On a test network, one relay's median time to insert a fetched endorser block into its transaction cache fell from 412 ms to 30 ms.

See [this update](https://updates.cardano.intersectmbo.org/2026-12-15-consensus/) for more details.

## **Developer Experience**

In its two latest updates, the developer experience team shared a new Developer Portal onboarding path. It starts with a working atomic swap and takes builders through writing, testing, and deploying a smart contract. The cardano-init 0.6.1 release also switched the fallback for public-network connections from hosted Blockfrost to Demeter.

See the [week 49](https://github.com/input-output-hk/devx-updates/blob/main/content/weekly/2026-W49.md) and [week 50](https://github.com/input-output-hk/devx-updates/blob/main/content/weekly/2026-W50.md) updates for more details. Follow the [atomic swap tutorial](https://developers.cardano.org/docs/developers/onboarding/tutorial/overview/) on the Cardano Developer Portal.

## **RESEARCH**

The **research** team joined the recent Intersect Technical Steering Committee session to discuss post-quantum security.  
  
Years of research by IOR and ARC have laid the groundwork for an accelerated 2027 post-quantum roadmap extending into 2027. If you missed the session, you can watch this clip to learn how we are building a post-quantum-ready Cardano:

[https://vimeo.com/1255431410?fl=tl&fe=ec&share=copy](https://vimeo.com/1255431410?fl=tl&fe=ec&share=copy)

The team also published a new [explainer](https://www.iog.io/api/research/pdf/explainer/NPVK3Z8B) for the [Do Not Discretize, Optimize: Almost Greedy Fictitious Play](https://www.iog.io/papers/do-not-discretize-optimize-almost-greedy-fictitious-play) paper.
