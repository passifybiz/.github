<div align="center">

# Passify

### Identity Proven. Assets Unlocked.

API-first identity and compliance for Solana real-world assets.<br/>
Verify an investor once; every platform reads the same on-chain attestation —
no PII on-chain, no contract redeploys.

[Website](https://passify.biz) ·
[Documentation](https://passify.biz/docs) ·
[API reference](https://passify.biz/api/openapi) ·
[Source](https://github.com/passifybiz/passify)

</div>

---

## Mission

Make compliant tokenization of real-world assets practical on Solana by
separating **identity** from **assets** — so verification happens once, stays
portable, and never puts personal data on-chain.

## What Passify is

Tokenized real-world assets must enforce who is allowed to hold and transfer
them. Today that logic is rebuilt on every platform, couples compliance rules to
smart contracts, and risks writing personal data on-chain.

Passify provides that layer as an API:

- An investor completes verification **once** through a KYC provider.
- Passify issues an **on-chain attestation** — a hash, public key, and metadata.
  No personal data is written on-chain.
- Any platform reads that attestation and **gates mint and transfer** against
  configurable compliance rules, without redeploying its program.


## How it works

```
                ┌──────────────┐
   Investor ───▶│  KYC provider │  (verification happens once, off-platform)
                └──────┬───────┘
                       │ result (no PII leaves the provider boundary)
                       ▼
   Platform  ────▶  Passify API  ────▶  On-chain attestation
   (your app)       │  - identity     (hash + pubkey + metadata, no PII)
                    │  - compliance rules (data, not contract code)
                    │  - mint / transfer gating (returns unsigned tx)
                    ▼
              Audit log + usage
```

Mint and transfer endpoints return **unsigned** transactions; signing stays with
the platform's wallet. Passify never holds platform keys.

## Where to start

| Repository | What it is |
| --- | --- |
| [**passify**](https://github.com/passifybiz/passify) | The platform: REST API, dashboard, OpenAPI 3.1 contract, and the TypeScript SDK (`packages/sdk`). |

New here? Clone `passify`, run `npm install && npm run dev`, and you have the
full verify → gate flow locally on SQLite with no external keys.

## Documentation

- **Guides & API reference:** https://passify.biz/docs
- **OpenAPI 3.1 specification:** https://passify.biz/api/openapi
- **TypeScript SDK:** [`packages/sdk`](https://github.com/passifybiz/passify/tree/main/packages/sdk)


## Security

We take security seriously and support coordinated disclosure. Report
vulnerabilities privately via **security@passify.biz** or GitHub's private
vulnerability reporting — never through a public issue. See the
[security policy](https://github.com/passifybiz/passify/blob/main/SECURITY.md).

## Contributing

Issues and pull requests are welcome. Start with the
[contributing guide](https://github.com/passifybiz/passify/blob/main/CONTRIBUTING.md)
and the
[code of conduct](https://github.com/passifybiz/passify/blob/main/CODE_OF_CONDUCT.md).

## License

Source-available under the **Functional Source License** (FSL-1.1-Apache-2.0),
which converts to Apache-2.0 two years after each release. See the
[license](https://github.com/passifybiz/passify/blob/main/LICENSE.md).

## Contact

- **Web:** https://passify.biz
- **Support:** support@passify.biz
- **Security:** security@passify.biz
- **X:** [@passifybiz](https://x.com/passifybiz)

<div align="center"><sub>Built for compliant tokenization on Solana.</sub></div>
