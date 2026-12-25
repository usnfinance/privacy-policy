# Privacy Policy — USN Finance

**Effective date:** 11/07/2026  
**Last updated:** 25/12/2026

## 1. Who we are

Operator of the **USN Finance** mobile application (the “App”, “we”, “us”). Legal details and contact information are in section 13 “Contact”.

The App is available on [Google Play](https://play.google.com/store/apps/details?id=com.usn.finance) (package ID `com.usn.finance`).

The current version of this Policy is always available at: [https://usnfinance.com/privacy-policy/en.html](https://usnfinance.com/privacy-policy/en.html)

Other languages: [Українська](https://usnfinance.com/privacy-policy/ua.html) · [Русский](https://usnfinance.com/privacy-policy/ru.html)

## 2. Overview

This Policy explains what personal and account-related data we collect, how we use it, who we share it with, and what rights you have.

By using the App, you agree to this Policy. If you do not agree, please do not use the App.

The App is intended for adults (18+) for personal and family financial tracking. We do not knowingly collect personal data from anyone under 18. If you believe a person under 18 has created an account, contact us at support@usnfinance.com and we will delete it.

## 3. Data we process

### 3.1. Account and profile

- **Email address** — for sign-in via magic link (one-time link sent by email) or via Google (the same address from the Google account);
- **Nickname** — set once at registration, one per account; displayed in accounting groups;
- **Interface language** — your preference settings.

If you sign in with Google, Google sends the sign-in service (Supabase) your email address, a technical Google account identifier, and the name and profile photo link from your Google account. The sign-in service stores this name and photo link in your sign-in record; the App does not display or use them. We use the email address for your account. You choose the nickname yourself. Your accounting data is not sent to Google when you sign in with Google.

### 3.2. Financial and accounting data

- transaction amounts, **account balances by currency**, dates, categories, accounting structure;
- group names;
- **encrypted on the device (AES-256-GCM) and stored on the server in encrypted form:** transaction notes, accounting object names, and all currency reference fields — **name**, **code**, and **symbol**;
- transaction amounts, **account balances** (amount and currency identifier), and dates are stored on the server in plain form; balances are updated based on entered transactions.

### 3.3. Cryptographic data

- public keys and encrypted private keys (for shared group access);
- on your device in secure storage: master key and group keys; session tokens are kept in the app’s regular local storage.

The **secret word** you set at registration (one for your whole profile) is **not sent to our server**. It is used only on your device to derive encryption keys.

### 3.4. Expense recognition (only when you request it)

At your request, the App may process:

- **document photos** (camera or gallery);
- **expense text** (paste, web page URL, QR/barcode);
- **category names** for matching line items.

This data is sent to our server (Supabase Edge Function) and then to **OpenAI** for automated recognition. Processing happens **within a single request**; the result is returned to the App.

Document content (image or text) is **not stored in our database**. We do **not** keep a recognition log. Processing by OpenAI is governed by [their privacy policy](https://openai.com/policies/privacy-policy).

OpenAI may keep the photo or text for up to 30 days to detect abuse.

When **AI Tokens** are charged for using a feature (if enabled), we may store **operational data only** in the database: AI Tokens charged, **OpenAI API request** token count (a technical metric, not your AI Tokens balance), profile and group identifiers — **not** document content.

### 3.5. Shared groups

If you invite a member to a group, we process the invitee’s **email address** to find a registered account and send an invitation.

### 3.6. Roles, access, and shared data

The App uses **accounting groups** — shared spaces where multiple users can maintain one set of financial records.

#### Access levels

**Account** — tied to your email. On first registration we create **one user profile**; your **nickname** is set once at registration and shown in every group you join. One email may belong to multiple accounting groups under the same profile.

**Group owner** — the user who created the group. The owner may:

- send invitations to other users by email;
- rename or delete the group;
- remove pending or declined invitations (members with **Pending** or **Declined** status);
- revoke access for active members;
- reactivate access for members with **Access revoked** status;
- see the member list and nicknames.

**Group member** — an invited user. They may accept or decline an invitation (**Pending** status). After accepting, they gain access to that group’s data like other active members (subject to encryption key availability, see below).

There is no separate “admin” role — only **owner** and **member**.

#### Member statuses

- **Pending** — invitation sent, not yet accepted;
- **Active** — full group access;
- **Declined** — invitation rejected;
- **Access revoked** — owner revoked access;
- **Deleted** — the user deleted their account. They appear in the group member list with this status and the common mark “deleted” instead of their former nickname; they have no access to group data. Past entries they created remain in the ledger. The profile identifier on those entries is kept.

Only **active** members use group data in the normal way. Members with **Deleted** status remain in the list with the mark “deleted” and cannot access the group. Access to a specific group’s data is provided in the context of your **current session** (the group selected in the App).

#### What other members can see

If you belong to a group, other members of that group with access to its data or member list can see **nicknames of group members** (including invited and access-revoked members) and membership status. Deleted accounts are shown with the common mark “deleted” instead of the former nickname.

**Active** members can additionally see:

- financial transactions, amounts, **account balances by currency**, dates, and accounting structure;
- who created or edited entries (profile identifier and nickname). For a deleted account, the nickname is replaced with “deleted”.

Other members’ emails are **not shown** in the group UI. Email is processed only when **inviting** someone — when the owner enters an address to find a registered user.

After a member deletes their account, their chosen **nickname is replaced** with the common mark “deleted”. Other members see this mark in the list with **Deleted** status and on that member’s past entries. Their email is no longer available. The profile identifier on those entries is kept.

#### Encryption key and read-only mode

Editing sensitive fields (notes, object names, currency fields, etc.) requires the **group encryption key** on your device, obtained via your **secret word** or recovered from secure device storage.

If the key is unavailable (for example, you signed in on a new device without entering your secret word), encrypted fields are shown **undecrypted** (as stored on the server), including **account and category names** in the object tree, **transaction notes**, and **currency reference fields** (name, code, symbol). Amounts, dates, and operation types (by category code) remain readable; in the transaction feed, the currency symbol may show as “#” without the key.

You **cannot** add, edit, or delete transactions until the key is restored (by entering your secret word or recovering from secure device storage, if available).

When inviting a member, the owner shares an encrypted group key tied to the invitee’s public key.

#### Deletion and retention within groups

- **Account deletion** permanently deletes every group you own, together with its data. In **other users’** groups, entries you created are kept so their financial records stay complete. Your account, email, and encryption keys are deleted. The nickname you chose at registration is replaced with the common mark “deleted”. The profile identifier on those entries is kept.
- **Group deletion** by the owner removes all group data for all members.
- **Access revocation** for an active member ends their access. Transactions they already entered in that group stay in the shared ledger.
- **Removing an invitation** (**Pending** or **Declined** status) deletes the membership record before the user joins the group.

### 3.7. Purchases and AI Tokens

#### In-app tokens (AI Tokens)

We store on the server your **current AI Tokens balance** and **history of grants and charges**. AI Tokens are spent on **paid AI-powered features** in the App (currently expense recognition; the list may expand). This data is used for limits and balance display. Content you send to AI is handled under the relevant feature’s rules (see § 3.4).

AI Tokens balance may also be granted **as a promo or administratively** (for example, a signup bonus), without a Google Play payment.

#### Subscription and AI Tokens purchases

When you purchase a subscription or **AI Tokens**:

- payment is processed through **Google Play**;
- we receive subscription/purchase status via **RevenueCat** (user profile identifier, product, validity period, transaction details; AI Tokens balance is updated on our server);
- before you sign in, the RevenueCat SDK creates an **anonymous identifier** on your device and sends it to RevenueCat together with basic device information (OS version, app version, and similar technical data), so that purchases can later be linked to your account and validated.

Payment card data is processed by Google Play, not by us.

### 3.8. Exchange rates

Exchange rates are stored per accounting group and used to **convert amounts in reports** into a currency you choose (using the rate on the transaction date). Transactions and account balances remain recorded in their original currencies.

To import reference rates, the App calls the public **Frankfurter** API (`api.frankfurter.dev`) with currency codes and dates. No personal data is sent in these requests. You may also enter and edit rates manually.

### 3.9. Data export

At your request, the App builds a JSON file with group data and offers to save it via the system share sheet. Where the file is saved is up to you.

The export’s `users` block includes only **profile identifier** (`user_id`) and **nickname** (`nikname`). Email is **not** included in the export. If the member has deleted their account, the nickname field contains the mark “deleted”, not their former nickname.

### 3.10. Technical data

- network requests to our backend (Supabase);
- session tokens to keep you signed in;
- profile and group identifiers on the server;
- **device region** — when a group is created, the App sends a country code to the server, for example `UZ`. On Android it is taken from the SIM card country or, if that is unavailable, from the language and region settings; on other platforms it is taken from the device settings. The phone number and other SIM card data are not read for this purpose. This code is used to choose the group's starting currency. GPS and precise location are not used. The country code is not stored separately in the profile.

We do **not** use third-party advertising or analytics SDKs (Firebase Analytics, Crashlytics, etc.) to track your behavior.

## 4. Why we process data

- registration, sign-in, and session management;
- storing and syncing your financial records;
- encrypting sensitive text fields on the device;
- collaboration in accounting groups and member access management;
- expense recognition at your request;
- building reports with conversion of amounts into a selected currency (exchange rates);
- choosing the starting currency of a new group from the device region;
- paid features (subscription, AI Tokens);
- data export;
- user support and legal compliance.

**Legal bases (GDPR):** contract performance (providing the app, and sending the document and category names when you start expense recognition, because the feature cannot work without that); legitimate interest (account security; keeping entries in other users’ groups so their records stay complete; incidental details of other people on a document you submit, such as a cashier’s name or part of a card number, used only to extract the expense and not stored by us).

## 5. Who we share data with

| Recipient | Purpose | Policy |
|-----------|---------|--------|
| **Supabase** | database hosting, authentication, server functions | [supabase.com/privacy](https://supabase.com/privacy) |
| **OpenAI** | expense recognition (your action) | [openai.com/policies/privacy-policy](https://openai.com/policies/privacy-policy) |
| **Google** | sign-in with a Google account (separate from Google Play payments) | [policies.google.com/privacy](https://policies.google.com/privacy) |
| **Google Play** | payments and subscriptions | [policies.google.com/privacy](https://policies.google.com/privacy) |
| **RevenueCat** | subscription and purchase management | [revenuecat.com/privacy](https://www.revenuecat.com/privacy) |
| **Frankfurter** | reference exchange rates | [frankfurter.dev](https://www.frankfurter.dev/) |

We share the data in the table only to run the App: sign-in, storing your records, expense recognition when you ask for it, payments, and exchange rates. We do **not sell** personal data and do **not share** it for advertising or marketing.

## 6. Where data is stored

Server data is hosted on **Supabase** (region: **Central Europe — Zurich, Switzerland**, `eu-central-2`). The expense recognition function runs in the same region.

Some data is also sent to providers in the United States: **OpenAI** (the photo, text, and category names when you start recognition; standard contractual clauses in OpenAI’s data processing terms), **RevenueCat** (purchase status and technical device data; standard contractual clauses in RevenueCat’s data processing terms), and **Google** (the email and account identifier for Google sign-in, and payments through Google Play; Google LLC participates in the EU–US Data Privacy Framework). You can email us for more detail about these safeguards.

Decrypted encryption keys are kept only on your device: they are encrypted with a key held in Android Keystore and stored in the app’s private storage. The server holds only encrypted copies, which can be unlocked with your secret word. Your sign-in session is stored separately in the app’s regular local storage, not in the Keystore.

## 7. Security

- encryption of sensitive fields on the device (AES-256-GCM) before storage on the server;
- asymmetric encryption (X25519) for group key exchange — also on the device;
- secure local storage for keys;
- group data access limited to group members (server access policies);
- data in transit over HTTPS.

No system is 100% secure, but we apply reasonable technical and organizational safeguards.

## 8. Retention

Data is kept while your account is active.

After **account deletion** (via “Delete account” in the App):

- your data and groups you own are permanently deleted;
- entries you created in other users’ groups are kept in those groups;
- your chosen nickname is replaced with the common mark “deleted”; the profile identifier may remain on those entries;
- your account and email are deleted; cryptographic profile data is deleted;
- your AI Tokens balance and ledger records associated with your account are deleted;
- paid subscription is cancelled on our side; to stop future charges, cancel the subscription manually in **Google Play**.

When **access is revoked** for an active member, they lose access to group data. Transactions they already entered in that group stay in the shared ledger.

## 9. Your rights

You may:

- view and edit your profile in the App;
- export group data (JSON);
- **delete your account** in the App;
- revoke camera/gallery permission in device settings;
- cancel your subscription in **Google Play**.

For access, correction, deletion, or restriction requests, contact: **[support@usnfinance.com]**.

Residents of the EU and other jurisdictions with applicable law may lodge a complaint with their supervisory authority.

## 10. Device permissions

| Permission | Purpose |
|------------|---------|
| **Internet** | sync, authentication, services |
| **Camera** | document photos, QR/barcode scan for document URL |
| **Gallery / photos** | pick a document image (only when you choose to) |
| **Biometrics / screen lock** | optional app unlock with fingerprint, face, or your device’s screen lock (PIN, pattern, or password); this data is checked by the operating system and never reaches the App or our server |

Permissions are requested when you use the related feature.

## 11. Links and web content

For documents by URL, the App may open a web page (WebView) or fetch its text. You enter or scan the link yourself. We do not control third-party website content.

## 12. Changes to this Policy

We may update this Policy. The last updated date is at the top. We may notify you of material changes in the App.

## 13. Contact

**FOP Nynko Serhii Fedorovych**  
Registered address: 17d Chervonoi Kalyny St., apt. 60, Kyiv, 02225, Ukraine  
Email: **support@usnfinance.com**
