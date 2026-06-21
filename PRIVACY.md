# Privacy Policy — SSO RelayState Rescue

_Last updated: 2026-06-21_

SSO RelayState Rescue ("the extension") is a browser tool that detects when a
multi-step single sign-on (SSO) redirect chain gets stuck on an identity
provider and helps you return to the page you originally tried to open.

This policy explains exactly what the extension does and does not do with your
data.

## Summary

- The extension does **not** collect, transmit, sell, or share any personal
  data.
- The extension makes **no network requests** of its own. There are no
  analytics, no tracking, no remote servers, and no third-party services.
- All processing happens **locally in your browser**. No data ever leaves your
  device through this extension.

## What the extension accesses

To detect a stuck SSO flow, the extension observes the URLs of the pages your
active tabs navigate to (via Chrome's `webNavigation` and `tabs` APIs). It uses
this only to:

1. Recognize when a tab enters a configured identity-provider chain.
2. Remember the URL of the page you were on **before** entering the chain (the
   "origin"), so it can offer to send you back there.

These URLs are evaluated in memory on your device and are used solely for the
above purpose.

## What the extension stores, and where

The extension uses Chrome's storage APIs only on your own device/profile:

- **Settings** (`chrome.storage.sync`): your configured provider chains and
  options (timeout, banner message, etc.). If you have Chrome Sync enabled,
  Chrome itself may sync these settings across your signed-in browsers through
  your Google account. That syncing is performed by Chrome, not by this
  extension, and the data consists only of your configuration — never browsing
  history.
- **Temporary per-tab state** (`chrome.storage.session`): for an active SSO
  flow, the extension temporarily keeps the origin URL and a few flags for the
  involved tab. This data is ephemeral — it is cleared when the tab is closed
  and does not survive a browser restart. It never leaves your device.

The extension does **not** store browsing history, page contents, credentials,
cookies, or any personally identifiable information.

## What the extension does on the page

When a flow appears stuck, the extension may inject a small banner (via the
`scripting` API) into the current tab offering a "Return to the original page"
button, or — if you enable auto-redirect in the options — navigate the tab back
to your saved origin URL. It does not read, modify, or exfiltrate page content.

## Permissions

- `webNavigation`, `tabs` — observe navigation to detect the SSO chain and the
  origin page, and to navigate back.
- `storage` — save your settings and temporary per-tab flow state on your
  device.
- `scripting` — inject/remove the on-page return banner.
- Host access (`<all_urls>`) — an SSO flow can begin on any website, so the
  extension must be able to recognize the origin and provider pages regardless
  of domain. Host access is used only for the detection and banner behavior
  described above; no site data is collected or transmitted.

## Data sharing

None. No data is sent to the developer or any third party.

## Changes to this policy

If this policy changes, the "Last updated" date above will be revised.

## Contact

Questions about this policy: info@infinipoint.io