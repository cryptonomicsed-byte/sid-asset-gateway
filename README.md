# sid-asset-gateway

Encrypted storage for the files behind a SID character (reference sheets, avatars, audio,
video, genome snapshots, backups). One interface over two backends, **Blossom** (media
distribution) and **Walrus** (durable archive), with an explicit map between their two
addressing systems. Part of the SID family; the standard itself is in
[`cryptonomicsed-byte/sid`](https://github.com/cryptonomicsed-byte/sid). MIT.

## Status

- **Tests:** 29 pass (`npm test`, Node 24). The tests use an in-memory backend.
- **Not run against a live network.** The Blossom and Walrus adapters follow their public HTTP
  APIs (endpoints were probed read-only on 2026-12-08, see the comments at the top of
  `src/backends/blossom.ts` and `walrus.ts`), but no upload has ever been made from this repo.
- **Renewal:** only the in-memory test backend implements `renew`. Blossom and Walrus report
  "skipped" (Walrus epoch extension is unverified), so renew by re-uploading before expiry.
- Private package (`"private": true`), version 0.0.1, not published.

## What it does

`gateway.store()` encrypts first (AES-256-GCM), then uploads only the ciphertext envelope to
the routed backend and, by default, to the other one too (redundancy). `gateway.retrieve()`
fetches, checks the stored hash, decrypts, checks the plaintext hash, and falls back to the next
location if one fails. `verify()` re-checks every location without decrypting. `renew()` extends
storage where a backend supports it and reports the rest.

Routing (`src/mapping.ts`): reference sheets, public avatars, audio, video, thumbnails and
generated media go to Blossom; encrypted character masters, genome snapshots, video masters,
memory backups, audit records and large asset manifests go to Walrus.

The encryption key never enters the gateway's output: a `KeyProvider` holds it and a reference
(`keyId`) is all that is stored.

## Hashes

At the SID boundary every hash is **bare lowercase hex SHA-256** (64 characters), the same form
`sid` uses. `bareHex()` accepts input with a `sha256:` prefix or in upper case and always returns
bare hex; `buildMapping` and `buildManifestEntry` apply it, so the asset manifest never contains a
`sha256:` prefix. (Earlier versions emitted `sha256:<hex>` in the manifest.)

## The manifest entry

`buildManifestEntry(ref)` produces the block that goes in a SID-associated asset manifest:
hashes, locations (URIs), key reference, storage terms. A deep check refuses any field named like
a secret (`secret`, `password`, `token`, `api_key`, `private_key`, `credential`, `mnemonic`,
`seed`, ...) and any PEM private key block. Hashes in it are what a certificate's `character`
section can point at.

## Develop

```sh
npm ci
npm run typecheck
npm test
```

`ci/github-actions-ci.yml` is a CI workflow (typecheck + tests). It is **inactive**: the token that
pushed it has no `workflow` scope. Add it as `.github/workflows/ci.yml` to turn CI on.

## Boundaries

No secrets in the repo or in manifests. Nothing is uploaded unless you construct a real backend
and call it.
