# sso-relaystate-rescue
A Chrome extension that works around RelayState loss in multi-step SSO redirect chains. It is provider-agnostic: you describe one or more chains, and if a tab walks forward through the providers and then gets stuck on one on the way back, the extension shows a banner with a button that returns you to the original page.
