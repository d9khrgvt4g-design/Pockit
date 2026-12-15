# Privacy Policy — Pockit

**Last updated:** December 14, 2026  
**Effective:** as of the date of publication

This policy describes how the **Pockit** mobile application (the "App") handles your information, in compliance with Colombia's Statutory Law 1581 of 2012 and Decree 1377 of 2013, and with Apple's App Store privacy guidelines.

## 1. Data controller

- **Name:** Juan Marulanda (natural person, independent developer)
- **Domicile:** Bogotá, Colombia
- **Contact email:** feedbackpockit@gmail.com

## 2. Core principle: your data stays on your device

Pockit runs **on your iPhone and, by default, with no connection to servers**. Except for the optional features in section 7, the App:

- **Does not collect, transmit, or store** your personal or financial data on any server, ours or third-party.
- **Does not require an account** or any identifying information.
- **Uses no advertising or tracking** of any kind and includes no third-party SDKs. The usage statistics in section 7.4 are our own, **include no financial data**, and can be turned off.
- The developer **has no access** to the information you record in the App.

If you do not enable automatic import (SMS or Apple Pay), turn off usage statistics (section 7.4), and do not convert your amounts to another currency at today's rate (section 7.5), no data leaves your device. The App Store privacy label reflects only the processing described in section 7: financial information, random identifiers, the subscription's purchase history, and usage data, all **not linked to your identity** and used solely for App functionality, abuse prevention, and improving the App.

## 3. Information the App stores locally on your device

Although no data is collected, the App stores locally, solely to function:

- **Financial data you enter:** transactions (expenses, income, savings), amounts, categories, notes, dates, savings goals, category budgets, recurring-transaction rules, and recent searches. These are kept in a local database encrypted by iOS with complete data protection (`NSFileProtectionComplete`).
- **Shared expenses:** the groups you create, the names of the people you add to each group, the group's expenses (description, amount, date, who paid, and how it was split), the payments recorded between you, and the group's activity history. Those people are just names you type: the App does not access your contacts, asks them for nothing, sends them nothing, and they do not need the App. This information is kept in the same encrypted local database, does not count toward your personal balances or budgets, and never leaves the device unless you share a group's summary (section 6). We recommend entering only the name or nickname you need to recognize each person.
- **Non-sensitive preferences:** theme, color palette, language, currency, and spending-pace settings, stored in the App's local preferences. No financial data is stored there.
- **Lock configuration:** the biometric-lock preference is stored in the system Keychain, restricted to this device and accessible only while the device is unlocked.

## 4. Face ID / Touch ID

If you enable the App lock, authentication is performed by iOS through the `LocalAuthentication` framework. The App **only receives the result (success or failure)**: it never accesses your biometric data, which remains under the exclusive control of Apple and your device's Secure Enclave.

## 5. Backups

If you have device backups enabled (iCloud or computer), Pockit's local database may be included in them. Those backups are managed by Apple according to your settings and Apple's privacy policy. Keys Pockit stores in the Keychain **do not migrate** to backups or other devices.

## 6. Data export (CSV) and group summaries

The App lets you export your transactions to a CSV file. This happens **only when you initiate it**, and you decide where to share or save the file. Once exported, protecting that file is your responsibility.

The same applies to a shared-expense group's summary (text, image, or PDF): it is created only when you ask for it, includes only that group—its members' names, expenses, and balances—and you choose who to share it with. We recommend sending it only to the people in the group. Pockit receives no copy.

## 7. Automatic transaction import (optional features)

Pockit can log transactions for you in two ways, both **off by default** and both based on Apple Shortcuts automations that you create and control yourself. You can have either, both, or neither enabled.

### 7.1 From your bank's SMS messages

Pockit can log transactions automatically from your bank's SMS messages, through an Apple Shortcuts automation that you create and control yourself. This feature is **off by default** and only works if you enable it in Settings.

- The App **does not read your messages**: it only receives the text of the SMS messages that your own Shortcuts automation sends to it (for example, your bank's).
- With the feature on, that text —along with your **category names** (so the expense can be classified into one of them) and your **currency code** (for example, USD, so the amount is read correctly)— is sent **encrypted (HTTPS)** to a server operated by the developer, which processes it with an artificial-intelligence provider (**Anthropic**) solely to extract the transaction's amount, merchant, and category.
- The SMS text is **not stored** on the server or by the AI provider (Anthropic does not use API data to train models), and it is **not linked to your identity**: the App sends no name, phone number, or accounts; only the random identifier described in section 7.3.
- Only the resulting amount, merchant, and category are saved on your device, like any transaction you enter by hand.
- If you correct the category of an imported transaction, that correction is stored **on your device only**, so texts from that merchant are filed the same way from then on; it is never sent to the server. You can review and delete it in Settings → Automation → "Category corrections".
- If there is no connection when the SMS arrives, the App stores the text **temporarily on your device, encrypted** (iOS complete data protection), to retry processing it when connectivity returns (when you open the App or another SMS arrives). That text is **deleted as soon as it is processed** or discarded, and is never sent while offline. If it cannot be processed after several days, it is deleted automatically.
- You can turn the feature off at any time in Settings and delete the automation from the Shortcuts app.

### 7.2 From your Apple Pay payments

Pockit can log the contactless payments you make with Apple Pay, using the Shortcuts "Transaction" automation. This feature is **off by default** and only runs if you turn it on in Settings.

- The App **has no access to Wallet**, to your transaction history, or to your card details. It only receives the amount and merchant name that your own Shortcuts automation hands to it, and only for contactless payments made with your iPhone or Apple Watch.
- The **amount never leaves your device**: it comes from your iPhone and is stored as is.
- To pick a category, only the **merchant name** is sent **encrypted (HTTPS)**, together with the **names of your categories** and your **currency code**, to the same server described in section 7.1. That name is neither stored nor linked to your identity.
- If you have previously corrected the category for that merchant, classification happens **on your device only** and nothing is sent to the server.
- If you are offline (or your phone is locked and the App can't open your data yet), the transaction is **still logged** with its correct amount and stays in the "Other" category for now. The next time you open the App with a connection, the merchant name is sent to choose the category, as described above. If that doesn't happen within 14 days, the transaction stays in "Other".
- If the same charge arrives through both paths (the Apple Pay payment and your bank's SMS), the App detects it and keeps **a single transaction**.
- You can turn the feature off at any time in Settings and delete the automation from the Shortcuts app.

### 7.3 Free plan, Pockit Pro, and App verification

The features in sections 7.1 and 7.2 use artificial intelligence, which has a cost per use. The free plan includes a limited number of **automatic entries per month** (each SMS read and each Apple Pay payment categorized counts as one); **Pockit Pro** has no such monthly limit, only a **fair use** cap to prevent abuse (see the Terms of Service, section 2). Recording an Apple Pay payment does not count, only choosing its category. To keep that count and prevent abuse:

- When installed, the App generates a **random identifier** that is unrelated to your name, phone number, Apple ID, or accounts, and sends it with each request described in sections 7.1 and 7.2. The server stores **only** that identifier and how many requests it has made that day and that month; those counts are **deleted automatically after 70 days without use**. So that reinstalling does not reset the count, the identifier is kept in your iPhone's Keychain even if you delete the App.
- To check that requests come from the genuine App and not from another program, the App uses Apple's **App Attest**: your iPhone generates a key and the server stores only its **public key** and a counter that prevents the same request from being repeated, with no data about you.
- If you have Pockit Pro, the App sends the **Apple-signed proof of purchase** (product, dates, and Apple's transaction number) to verify the subscription. The server stores that transaction number, the identifiers of the installations using it (up to 5 at a time) with the **date each was last used**, and how many requests the subscription has made that day and that month. This is used to prevent a subscription from being shared or abused. It **does not receive** your name, email, or payment method: Apple handles those.
- If you are on the free plan and have already used the month's automatic entries, the text of incoming SMS is stored **on your device, encrypted, without being sent**, for up to **60 days**: if you subscribe to Pockit Pro it is processed then (with the date it arrived); otherwise it is deleted.
- None of this data is used for advertising or shared with third parties.

### 7.4 Usage statistics

To learn which parts of Pockit work and which ones confuse people, the App sends **usage events** to the same developer server: for example, which welcome steps were viewed, that the plans screen was opened, that a plan was chosen, that a purchase was started or completed (plan, store price, and whether an offer code was used), that an offer code was redeemed (only the offer's name, never the code you typed), that purchases were restored, that a shortcut was set up, or that a transaction was logged automatically (and whether it came from an SMS or Apple Pay).

- Events come from a **closed list** and **never include** your transaction amounts, merchants, categories, notes, or the text of your messages. The server discards any data that is not on that list.
- They carry their **own random identifier**, different from the one in section 7.3 and unrelated to your name, number, Apple ID, or accounts. It changes when you use "Delete account".
- They are used only to improve the App: never for advertising, and they are not shared with third parties. The server keeps them for **up to 13 months** and then deletes them.
- You can turn them off in **Settings → Data → "Share usage statistics"**; doing so deletes any events that had not been sent yet.

### 7.5 Changing currency at today's rate (Pockit Pro)

Pockit picks its currency from your iPhone's region, and you can change it in Settings → Currency. If you already have amounts recorded, you can keep the same numbers in the new currency —this happens **only on your device**— or, with Pockit Pro, convert them at today's exchange rate.

- To convert, the App asks the same developer server for the rate and sends **only the codes of the two currencies** (for example, USD and CAD), together with the random identifier, the App Attest verification, and the purchase record from section 7.3 to confirm that you have Pockit Pro.
- **Your amounts never leave the device**: the server only returns the rate, and the conversion happens on your iPhone.
- The server gets the rate from a public exchange-rate provider (ExchangeRate-API) by requesting only the currency code; that provider receives no data about you or your device. The server does not keep which currencies you looked up.

## 8. System permissions

Pockit only requests, optionally, the **Face ID** permission to protect access to the App and the **notifications** permission to let you know when it logs a transaction, when your Pockit Pro trial is about to end, or if the SMS shortcut still needs to be set up. It does not request access to location, contacts, camera, microphone, photos, or any other device data. The App has no access to your messages or to Wallet: SMS messages and payment data only reach Pockit if your Shortcuts automation sends them to it.

## 9. Retention and deletion

Your data remains on your device until you delete it. You can:

- Delete individual transactions, goals, or categories within the App.
- Use **"Delete account"** in Settings, which permanently erases all transactions, budgets, goals, and shared-expense groups stored on the device.
- Uninstall the App, which removes its local database.

The server does not store your transactions. It keeps only the technical data in section 7.3: the random identifier with its daily and monthly counts (deleted automatically after 70 days without use), the App Attest public key with its counter and, if you are Pro, Apple's transaction number with the installations using it, the date each was last used, and its counts; and, unless you turned them off, the usage statistics in section 7.4 (up to 13 months). You can request their deletion at the contact email.

## 10. Your rights (habeas data)

Under articles 8, 14, and 15 of Law 1581 of 2012, you have the right to know, update, rectify, and delete your information, and to revoke any authorization. Because of the App's local-only design, **you exercise these rights directly and without intermediaries**, by editing or deleting your information inside Pockit.

For questions or claims regarding this policy, write to **feedbackpockit@gmail.com**. Inquiries will be answered within a maximum of ten (10) business days and claims within a maximum of fifteen (15) business days from receipt, as required by law. If you believe your rights have been violated, you may contact Colombia's **Superintendence of Industry and Commerce (SIC)** — [www.sic.gov.co](https://www.sic.gov.co) — after first raising the inquiry or claim with the controller.

## 11. Minors

Pockit is not directed at minors and does not collect data from anyone, including minors. Processing of children's and adolescents' data is subject to article 7 of Law 1581 of 2012.

## 12. Changes to this policy

Any change will be published on this page and reflected in the "last updated" date. If a change involved new processing purposes, it would be announced before taking effect through the App or the App Store listing.

## 13. Contact

Juan Marulanda — feedbackpockit@gmail.com
