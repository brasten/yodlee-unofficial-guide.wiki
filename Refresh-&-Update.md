[1.1-migration]: https://developer.yodlee.com/Yodlee_API/docs/v1_1/Migrating_Yodlee_API_1_0_To_1_1_New

⚠️ This page makes heavy use of document-specific terms that may have slightly different meanings from Yodlee's. Specifically **REFRESH** and **UPDATE** and related terms. If needed, please review the [definitions](Home#definitions) section.

# Overview

~~~
┌─────────────┐            ┌────────┐           ┌──────────────┐
│ Institution │──REFRESH──▶│ Yodlee │──UPDATE──▶│ API Customer │
└─────────────┘            └────────┘           └──────────────┘
~~~

A **REFRESH** is this document's term for the `Institution -> Yodlee` interaction. During a refresh, Yodlee retrieves new information from an Institution on behalf of a customer/user. There are two sub-types of refresh:

  - An **AUTO-REFRESH** is a refresh initiated by Yodlee of their own volition by schedule or other means. Yodlee
    refers to this as auto refresh, cache refresh, etc.
  - An **INTERACTIVE REFRESH** is a refresh initiated by a CUSTOMER on behalf of a USER. The user is presumed to be
    presently interacting with the customers' product. There are two ways to initiate an Interactive Refresh:
      - **API-BASED** interactive refreshes are triggered by the customer using the `PUT /providerAccounts` API.
        *It is expected that the customer's site will present in-progress information to the user, and has implemented
        a custom UX for presenting MFA challenges to the user.<sup>(NOTE: Move this last sentence to an implementation 
        section at some point, it's not really a part of the definition itself.)</sup>*
      - **WIDGET-BASED** interactive refreshes are driven by Yodlee's Fastlink UX exclusively.

An **UPDATE** is this document's term for the `Yodlee -> API Customer` interaction. During an update, the customer
retrieves new information from Yodlee. The most obvious form of this is pulling new data via the relevant APIs 
(accounts, transactions, etc). But this also refers to the process utilizing the Data Extract API.

  Possible sources of confusion:
  - Yodlee seems to be using the term "Update" to refer to Refresh in some cases.
  - YSL 1.0 -> 1.1 changed some field names replacing the word "refresh" with "update." Why? 

### Interactive Refresh / Account Status

#### Fields That Help Display the Refresh and Edit Credentials Options
<sup>... from [1.1 Migration Guide][1.1-migration]</sup>

> The account.updateEligibility field provided in the GET accounts endpoint can be used to display the refresh 
> or edit credentials options.
>
> The refresh or retrieve the latest updates option can be displayed to your users when the value is 
> account.updateEligibility = ALLOW_UPDATE.
>
> The edit credentials option can be displayed when the value is account.updateEligibility = ALLOW_UPDATE_WITH_CREDENTIALS.
>
> Note: When the refresh is not allowed due to incorrect or expired credentials, the edit credential option should 
> be provided in the response.


### Auto Refresh

#### Enabled/Disabled

There are a number of places in the YSL API that provide hints as to the AutoRefresh status for a given account. 
They don't always seem to agree and it's not entirely obvious which settings take precedence. One is writeable, but 
it's unclear if it can override more restrictive settings or not (can you enable autoRefresh for an account when 
the associated Provider has it's autoRefresh DISABLED?).

- `ProviderAccount.preferences.isAutoRefreshEnabled` is a settable preference. Does it override all other information?
- `Account.autoRefresh.status` -> shouldn't this be on the `ProviderAccount`?
- `ProviderAccount.dataset[].nextUpdateScheduled` and `Account.dataset[].nextUpdateScheduled`
  - are these two different values or the same value returned in two different locations?
- `Provider.isAutoRefreshEnabled`
