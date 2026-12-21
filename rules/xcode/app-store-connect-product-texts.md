---
description: An approved in-app purchase's or subscription's display name and description cannot be edited through the App Store Connect API — edit them in the web form, which keeps the approved text live beside a draft and replaces it on approval
---

# Approved Product Texts Are Edited in the Web Form, Never Through the API

Once an in-app purchase or a subscription is approved, its localized display name and description
are locked to the API. A `PATCH` on the localization is refused:

- one-time purchase (`inAppPurchaseLocalizations`): `409 IAP_VERSION_UNMODIFIABLE`;
- subscription (`subscriptionLocalizations`): "Cannot edit SubscriptionLocalization when it is in
  ACTIVE state".

The App Store Connect web form edits them. What it does is not documented, so it is stated here as
measured (2026-11 to 2026-12):

1. **Saving adds a second localization for that locale**, in `PREPARE_FOR_SUBMISSION`. The approved
   one stays as it is and keeps showing on the store while the new text waits.
2. **The draft goes to review with the product**: the product's "Add for Review", submitted together
   with an app version.
3. **On approval the draft replaces the old localization.** Afterwards each locale has exactly one
   `APPROVED` localization, carrying the new text. Nothing is left to delete.

Read the outcome back from the API instead of the web form:

```sh
GET /v2/inAppPurchases/<id>/inAppPurchaseLocalizations
GET /v1/subscriptions/<id>/subscriptionLocalizations
```

Two localizations for one locale before review are expected, not a fault. Two `APPROVED` ones
after review would be news and is worth reporting.

Rationale: the refusal looks like a permissions or payload bug and invites retries, or deleting
the approved localization to make room. Neither is needed. The two rows also look like clutter to
clean up after the release, and they are not.
