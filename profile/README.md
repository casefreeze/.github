<p align="center"><img src="https://raw.githubusercontent.com/casefreeze/.github/main/profile/logo.svg" alt="CaseFreeze logo" width="128"></p>

<h1 align="center">Built for Stellar</h1>

[![Built for Stellar](https://img.shields.io/badge/built%20for-Stellar-000000?logo=stellar&logoColor=white)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/smart%20contract-Soroban-7B61FF)](https://developers.stellar.org/docs/build/smart-contracts/overview)
[![Documentation](https://img.shields.io/badge/read-documentation-blue)](https://github.com/casefreeze/contracts/blob/main/docs/README.md)
[![Try it](https://img.shields.io/badge/try%20it-in%20your%20browser-brightgreen)](https://casefreeze.github.io/record/try/)

## Due process for token freezes on Stellar

An issuer of a regulated token on Stellar can freeze a holder's money with one signed transaction. The network records
that it happened, not why, when it ends or how the holder can object.

**CaseFreeze makes a freeze a case:** a reason, a second officer, an end and an appeal, run by a Soroban contract on
Stellar.

### **[Try it yourself in your browser](https://casefreeze.github.io/record/try/)**

Be the holder: get frozen, try to pay, appeal. Every step is a real call on Stellar testnet, with nothing to install.

| Repository | What it is |
|---|---|
| **[contracts](https://github.com/casefreeze/contracts)** | the case rules, a Soroban contract written in Rust |
| **[kit](https://github.com/casefreeze/kit)** | the Stellar command line for issuers and holders, written in Go |
| **[record](https://github.com/casefreeze/record)** | the public page of one contract's cases, written in Go |

**Documentation:** [All documents](https://github.com/casefreeze/contracts/blob/main/docs/README.md) ·
[What a freeze on Stellar does](https://github.com/casefreeze/contracts/blob/main/docs/FREEZES.md) ·
[Example cases](https://casefreeze.github.io/record/)

Testnet only. Not audited. It is not a court, and it does not stop an issuer using its own key. A case is not a guarantee that tokens cannot move:
[what it does not stop](https://github.com/casefreeze/contracts/blob/main/docs/LIMITATIONS.md).
