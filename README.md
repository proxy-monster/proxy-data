# proxy-data

Open data on proxy providers, maintained by [proxy.monster](https://proxy.monster/data/). Two datasets, one row per provider, each row checked on the provider's own pages and linked to its source.

| Dataset | Page | Files |
|---|---|---|
| Proxy KYC Index: when each provider asks for an identity check, what it asks for, and whether paying in crypto needs an ID | [proxy.monster/data/proxy-kyc-index](https://proxy.monster/data/proxy-kyc-index/) | [CSV](proxy-kyc-index.csv) · [JSON](proxy-kyc-index.json) |
| Crypto payment matrix: coins listed, Monero (direct or via a processor), processor named, card option, ID to pay in crypto | [proxy.monster/data/crypto-proxy-payments](https://proxy.monster/data/crypto-proxy-payments/) | [CSV](crypto-proxy-payments.csv) · [JSON](crypto-proxy-payments.json) |

Also on [Hugging Face](https://huggingface.co/datasets/proxy-monster/proxy-provider-kyc-index) (with an [explorer](https://huggingface.co/spaces/proxy-monster/proxy-kyc-index-explorer)) and [Kaggle](https://www.kaggle.com/datasets/proxymonster/proxy-provider-kyc-index), synced automatically from this repository.

**Last checked: 16 December 2026. 33 providers.**

## Columns

- `idCheck`: `never`, `listed-cases` (the provider names what triggers a check), `always` (every customer, at least for residential), `not-stated`.
- `cryptoId`: is an ID asked to pay in crypto? `no`, `yes`, `no-crypto` (crypto not accepted), `processor-may` (not by the provider, but its crypto processor may run its own check), `not-stated`.
- `monero`: `native` (paid to the provider's own address), `processor`, `accepted` (listed, method not stated), `no`, `not-listed` (coin not named on the provider's pages).
- `kycSource`, `paySource`: the provider page each row is based on. `checked`: date of the check. `notes`: contradictions between a provider's pages and other caveats.

## Method

Only the provider's own pages (KYC policy, terms, help center, payment page). No accounts opened, nothing bought, nobody contacted. A rule that only shows inside a dashboard is `not-stated`. Rules change often: check the source before you rely on a row.

proxy.monster is a proxy provider and is included as the first row.

## Corrections

Open an issue with the provider, the field and a link to the page that shows the change.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite "proxy.monster" with a link to https://proxy.monster/data/.

## More from proxy.monster

- [proxy-monster/mcp](https://github.com/proxy-monster/mcp): remote MCP server for Claude, ChatGPT and Cursor
- [proxy-monster/docs](https://github.com/proxy-monster/docs): REST API, OpenAPI, proxy connection guides and code examples ([Discussions](https://github.com/proxy-monster/docs/discussions))
- [proxy-monster/free-proxy-list](https://github.com/proxy-monster/free-proxy-list): free HTTP, HTTPS, SOCKS4 and SOCKS5 proxies, tested every few minutes

## Changelog

- 2026-12-17: proxy.monster: crypto processor added (Cryptio). IPRoyal: note completed, its pages disagree on who is checked.
- 2026-12-16: first edition, 33 providers.
