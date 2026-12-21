# Renubird privacy policy

[简体中文](zh-Hans/README.md) · [繁體中文](zh-Hant/README.md) · [한국어](ko/README.md)

Cortexia System · Updated December 21, 2026

[Renubird support](SUPPORT.md) · [Request deletion of Renubird data](ACCOUNT-DELETION.md)

## Records and reminders

Renubird stores subscriptions, bills, trial dates, payment history, expenses, travel entries, debt records, notes and reminder preferences on your device. The app uses those records to calculate totals and schedule local reminders. It does not request access to your bank account or email inbox.

When Renubird needs a conversion rate, it sends currency codes to Frankfurter. The request does not include payment amounts, service names or notes. The service receives connection information such as your IP address.

When you choose to export or share your records, the resulting file can include amounts hidden on screen. The destination you choose may keep a copy. Review the file before sharing and remove exported copies separately if needed.

## Accounts

In Renubird 3.0.1 for Android and iOS, choose **Continue without signing in** to keep using local tracking. If you sign in with email and password, Google or Apple, Firebase Authentication and your chosen provider process your email address and sign-in credentials. Google may also provide a profile photo for display. The account service on Vercel checks your identity and stores your account ID, status and optional display name in Neon PostgreSQL. Your device stores session credentials securely. Signing in does not upload your ledger. You can move existing records to the signed-in account on this device or keep them separate.

Renubird 2.2.0 for Android works without creating an account. In other versions that offer optional accounts, Firebase Authentication and the sign-in provider process sign-in. The account service uses your account identifier and may store your display name in Neon PostgreSQL. Session credentials are stored securely on your device. Signing in does not upload your local ledger.

## Purchases

Where purchases are available, the relevant app store processes payment. RevenueCat processes app user identifiers, product and purchase history, receipts or transaction information and limited connection information to verify or restore access. It can derive an approximate country from an IP address. We do not receive full payment card details.

## Retention, deletion and contact

Local records remain until cleared or removed from the device. Use [the deletion instructions](ACCOUNT-DELETION.md) to clear records and reminders or to request deletion of purchase-related information and any account associated with a version that offers sign-in.

We receive the address and content of support emails and keep them as needed to resolve the request. Information required for security, disputes or legal obligations may be retained for those purposes. The stores and RevenueCat may retain records under their own policies or applicable obligations.

Contact [Cortexia System support](mailto:kopukfad@gmail.com) to request access, correction or deletion, or to ask about this policy.
