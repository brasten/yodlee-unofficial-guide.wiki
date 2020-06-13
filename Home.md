# Yodlee YSL 1.1: The Unofficial Companion Guide

This is an attempt to capture and understand many areas of Yodlee's system that are surprising, poorly documented, or simply not yet understood (by myself, or many others).

This is NOT intended to document the parts of Yodlee's API that are already well-documented. Though, certainly,
in the context of documented surprising behavior it will often be necessary to describe what the expected
behavior is.

If you have additional confusing, unexpected or undocumented behaviors please do contribute (through issues or PR).

If your experience or understanding differs from that described here, let us know! This whole exercise is
an experiment in collectively documenting the messy bits.

#### Format

Documentation is not one of my stronger skills in the most ideal circumstances. It is, at the moment, more important to me
to collect the questions / guesses / descriptions / etc than to organize them.

As such, this document will tend to be a collection of BUCKETS in which barely-related items are throw 
together. As information grows around a particular topic, it might be re-organized.

## References ##

- [Data Model][data-model]
- [API Reference][api-reference]
- [Release Notes][release-notes]
- [1.0 -> 1.1 Migration Guide][1.1-migration]

## Definitions ##

Yodlee is inconsistent with their domain language across their API and documents. In cases where this is especially
confusing, I've chosen specific domain terms to describe Yodlee's behavior and tried to remain consistent.

In the table below, the AKA column provides the term(s) Yodlee uses if different from the one the document uses.

| Term | Description | AKA |
| ---- | ----------- | --- |
| **CUSTOMER** | the entity that pays Yodlee for access to the APIs | Customer; sometimes "cobrand" |
| **USER** | the CUSTOMER's customers. | |
| **REFRESH** | Yodlee retrieves new information from an Institution on behalf of a customer/user | sometimes "update", confusingly |
| **AUTO-REFRESH** | initiated by Yodlee by schedule or other means | background refresh; cache update |
| **INTERACTIVE REFRESH** | initiated by a CUSTOMER on behalf of a USER | TBD |
| **UPDATE** | the CUSTOMER retrieves new information from Yodlee | "Data Extract" is used sometimes as it's a specific implementation of UPDATE |


## BUCKET: Hints on Intentions ##

Yodlee's documentation tends to lack detailed explanation of how a given data model or API is intended to be used.

As such, here is a collection of hints for various parts of their API. Ideally each of these is given its own
section with detailed explanations once those are available or figured out.

- `ProviderAccount.dataset[]` vs `Account(s).dataset[]`: are they the same? Experience shows they are NOT, which came as a surprise.
  - *"Previously, to detect the success of the aggregation process, you checked statusCode at the account-level. In Yodlee Core API v1.1 you have to check the dataset.additionalStatus at the account-level."*<sup>(1)</sup>  Why "account-level?"
  - *"The account.updateEligibility field provided in the GET accounts endpoint can be used to display the refresh or edit credentials options."*<sup>(1)</sup> `account.updateEligibility` isn't even a thing, but assuming they mean account-level dataset.updateEligibility.

- Does this rename signify something important?? Because the original names *seem* more accurate.*
  - `nextRefreshScheduled` -> `nextUpdateScheduled`
  - `lastRefreshed` -> `lastUpdated`
  - `lastRefreshAttempt` -> `lastUpdateAttempt`


## BUCKET: List of things to expand (YSL 1.1) ##

- `autoRefresh` on Account model
  - doesn't it make more sense on ProviderAccount?
  - will it actually be different between Accounts on a given ProviderAccount?
 
- `ProviderAccount.dataset[].lastUpdated` does not seem to be updated after a PARTIAL_SUCCESS. However, on 
  the ProviderAccount's Accounts, `dataset[].lastUpdated` IS updated. Intentional?


Footnotes
1. [https://developer.yodlee.com/Yodlee_API/docs/v1_1/Migrating_Yodlee_API_1_0_To_1_1_New][1.1-migration]

[release-notes]: https://developer.yodlee.com/Yodlee_API/Release_Notes
[1.1-migration]: https://developer.yodlee.com/Yodlee_API/docs/v1_1/Migrating_Yodlee_API_1_0_To_1_1_New
[api-reference]: https://developer.yodlee.com/api-reference
[data-model]: https://developer.yodlee.com/docs/api/1.1/Data_Model
