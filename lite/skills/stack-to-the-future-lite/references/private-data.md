# Private data rules

The atlas is meant to be shared, so it must never carry a private value. This edition has no script to scrub them: you are the filter. These rules apply to inventory, facts, the atlas and walkthroughs.

## Files you never open

Match on the file name (any folder):

- `.env`, `.env.*`, `*.env`
- `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.jks`, `*.keystore`
- `id_rsa*`, `id_dsa*`, `id_ecdsa*`, `id_ed25519*`
- `secrets.*`, `credentials*`
- `.npmrc`, `.pypirc`, `.netrc`, `.htpasswd`

List such a file in the inventory as "private, not opened". If the user asks for a walkthrough of one, say it is private and stop. Don't search inside them either.

## Values you never copy

When a line you read holds any of these, write `[REDACTED]` in its place wherever you quote or describe it, and never reconstruct, shorten or hint at the value:

- a private key block (`-----BEGIN ... PRIVATE KEY-----`)
- a cloud access key id (starts `AKIA` or `ASIA` plus 16 capitals or digits)
- a GitHub, Slack, Stripe, Google or AI-provider access string (prefixes such as `ghp_`, `github_pat_`, `xox`, `sk_live_`, `sk_test_`, `AIza`, `sk-`)
- a JSON web token (three dot-separated parts starting `eyJ`)
- the password part of a connection URL (`scheme://user:THIS@host`)
- any quoted string of 8+ characters assigned to a name containing key, secret, token, password, pwd, credential or dsn
- any unquoted value of 8+ characters assigned to such a name at the start of a line

Names are fine; values are not. `Settings.smtp_password` can be a bone label; what it is set to cannot appear anywhere.

## Before you finish

Re-read `ATLAS.md`, `facts.md` and any walkthrough you wrote, looking only for the patterns above. Replace anything you find with `[REDACTED]` before reporting to the user.
