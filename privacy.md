---
title: Asset Tracker — Privacy Policy
---

# Asset Tracker — Privacy Policy

_Last updated: 30 May 2026_

**Asset Tracker** ("the App") is a personal asset-tracking application for property, stocks, and cryptocurrency. This document describes what the App does — and does not — do with your data.

## 1. Data collected by the App

**None.** The App does not collect, transmit, or store any personally identifiable information on its developer's servers. There is no account system, no analytics SDK, no advertising SDK, no crash-reporting service, and no telemetry.

All asset records you create (names, values, notes, addresses, tickers, quantities, etc.) are stored **only on your device**, in the App's private local storage (`AsyncStorage` on iOS/Android, browser `localStorage` on web).

## 2. Network requests made by the App

When you tap **Refresh Prices**, the App makes anonymous HTTPS requests to public market-data APIs to retrieve current prices:

- **CoinGecko** (`https://api.coingecko.com`) — used for cryptocurrency prices. No API key, no account, no personal data is sent. Only the symbols you hold (e.g. `BTC`, `ETH`) are queried.
- **Finnhub** (`https://finnhub.io`) — used for stock prices, **only if** you voluntarily enter a Finnhub API key in the Settings screen. The key is stored locally on your device and is sent only to Finnhub when you refresh prices.

These third-party services have their own privacy policies:
- CoinGecko: https://www.coingecko.com/en/privacy
- Finnhub: https://finnhub.io/policies/privacy

The App's developer does not see, log, or receive any of this traffic.

## 3. Permissions

- **Biometric / Fingerprint** (Android `USE_BIOMETRIC`, `USE_FINGERPRINT`; iOS Face ID / Touch ID): Used **only** to unlock the app on launch when you enable the optional biometric lock in Settings. Authentication is performed locally by your device's operating system; no biometric data ever leaves your device or reaches the App's developer.
- **Storage**: Used **only** to read/write the encrypted backup file you choose to export or import.

## 4. Encrypted backups

When you export a backup, your asset data is encrypted on your device using **AES-256** with a key derived (via PBKDF2) from a password you supply. The encrypted file is saved to a location you choose on your own device or cloud-storage app. The App's developer never receives or has access to this file or the password.

## 5. Children

The App is not directed to children under 13 and does not knowingly collect any data from anyone.

## 6. Changes

Material changes to this policy will update the "Last updated" date above. Because no contact data is collected, you will not be notified directly; please re-check this page when updating the App.

## 7. Contact

For questions about this policy, open an issue at https://github.com/wampzi/asset-tracker
