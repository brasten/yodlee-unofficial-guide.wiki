Various thresholds I'm aware of -- don't fully understand how they relate to each other.

### Refresh Cool-down
There is (usually?) a period of time after a ProviderAccount has been (interactively?) refreshed in which it 
cannot be refreshed again. The value seems to be **15 minutes** generally.

This affects the `providerAccount.datasets[].updateEligibility` field.

- ⚠️ I have observed some instances where the refresh cool-down period doesn't even appear to apply. I'm
not aware of why that would be or if it is intentional or a fluke.
- ⚠️ `updateEligibility` switches from `DISALLOWED` to `ALLOWED` after the cool-down period expires. However,
it does not appear that this qualifies as a Refresh Event (no webhook is received).
  - *Open question: does this count as a Data Extract event?*

### "max_refresh_threshold"

Maximum of **[number]** **[interactive|auto]** refreshes per **[unit]** per day.

The exact details are not clear.
- *[number]* seems to be **10**.
- *[unit]* is ...? User? ProviderAccount? (If user, what if they have more than *[number]* provider accounts? Pick your favorite?)
- Interactive Refreshes only? I assume this doesn't apply to Auto Updates.
  - ⚠️ *this would be a big important detail to discover if it DOES apply to Auto Updates!*

### "user_total_requests_limit"

Per internal communication, **X** is currently **30**.

Tends to *lock out* users if they aggregate more than X "accounts." I believe this to mean ProviderAccounts, not Accounts. Can have users "whitelisted" through support, it seems. The exact mechanism and intent of this is not understood.

- "lock out" means that users report Fastlink is giving them "Max Threshold" error messages when they try to
  refresh or edit accounts.
