# SSO RelayState Rescue

A Chrome extension (Manifest V3) that works around RelayState loss in
multi-step SSO redirect chains. It is provider-agnostic: you describe one or
more chains, and if a tab walks forward through the providers and then gets
stuck on one on the way back, the extension shows a banner with a button that
returns you to the original page.

## Concept

A chain is an ordered list of hop patterns. Define several chains, separated by
a comma or a new line:

```
*.slack.com -> *.onelogin.com -> auth.infinipoint.io,
* -> accounts.google.com -> *.onelogin.com -> auth.infinipoint.io
```

Each hop is a host pattern:

- `*` — any host.
- `*.example.com` — the apex `example.com` and any subdomain of it.
- `example.com` — exact host only.

- **origin** — the first hop (`hops[0]`). This is where the user actually wanted
  to go and what the button sends them back to. Use `*` to match any page, or a
  pattern like `*.slack.com` to scope a chain to a specific origin.
- **providers** — the remaining hops, in order. The identity providers.

A flow is rescued only when it matches a chain template: the captured origin
matches some chain's `hops[0]` and the provider the tab is stuck on belongs to
that same chain's hops.

Typical bug: the user goes `origin -> p1 -> ... -> pN`, the last provider works
fine, but on the way back a RelayState / request context is lost and the tab
parks on an earlier provider instead of returning to the origin.

## How it works

- Watches navigation across all tabs (`webNavigation`).
- Remembers the last non-provider page as the origin (committed non-redirect
  pages are authoritative; pure server-redirect chains are seeded from the
  first requested URL).
- Marks the flow as "deepest reached" when the tab hits the last hop of a chain.
- After a provider page finishes loading it waits `stuckTimeoutMs`. If the tab
  has not returned to a non-provider page by then, it injects a banner with a
  button via `chrome.scripting`.
- The button navigates the tab to the saved origin URL → SSO restarts and,
  with the device/auth steps already passed, usually completes.

## Settings

| Field | Default | Purpose |
|-------|---------|---------|
| Chains | (your chains) | comma/new-line separated; `->` separated hop patterns |
| Stuck timeout | `8000` ms | how long to wait for provider → origin |
| Require last hop | on | only trigger if the chain's last hop was reached |
| Auto redirect | off | navigate straight to the origin instead of showing the banner |
| Banner text | … | message shown on the banner |

When **Auto redirect** is on, the tab is sent to the saved origin URL the moment
it is detected as stuck — the same destination the banner button would use, just
without the banner or the click.

Notes:

- Hop matching: a bare host (`auth.infinipoint.io`) is an exact match; use
  `*.onelogin.com` to cover subdomains like `company.onelogin.com`; `*` matches
  any host.
- List every provider/SSO host you pass through in the chain. Anything not
  listed is treated as a real destination (origin).

## Installation (unpacked)

1. Open `chrome://extensions`.
2. Enable "Developer mode".
3. Click "Load unpacked" and select this folder.
4. Open the options page and define your chains.
