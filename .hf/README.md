---
license: cc-by-4.0
pretty_name: Proxy Provider KYC Index and Crypto Payment Matrix
language:
- en
size_categories:
- n<1K
task_categories:
- tabular-classification
tags:
- proxies
- proxy-providers
- kyc
- privacy
- cryptocurrency
- monero
- web-scraping
- open-data
configs:
- config_name: kyc_index
  default: true
  data_files: proxy-kyc-index.csv
- config_name: crypto_payments
  data_files: crypto-proxy-payments.csv
---

# Proxy Provider KYC Index and Crypto Payment Matrix

Open data on **33 proxy providers**, maintained by [proxy.monster](https://proxy.monster/data/?utm_source=huggingface&utm_medium=dataset&utm_campaign=proxy-data). One row per provider, each row checked on the provider's own pages and linked to its source.

| Config | What it answers | Page |
|---|---|---|
| `kyc_index` | When does each provider ask for an identity check (KYC), what does it ask for, and does paying in crypto need an ID? | [proxy.monster/data/proxy-kyc-index](https://proxy.monster/data/proxy-kyc-index/?utm_source=huggingface&utm_medium=dataset&utm_campaign=proxy-data) |
| `crypto_payments` | Which coins does each provider take, is Monero paid directly or through a processor, which processor, is there a card option? | [proxy.monster/data/crypto-proxy-payments](https://proxy.monster/data/crypto-proxy-payments/?utm_source=huggingface&utm_medium=dataset&utm_campaign=proxy-data) |

```python
from datasets import load_dataset

kyc = load_dataset("proxy-monster/proxy-provider-kyc-index", "kyc_index", split="train")
pay = load_dataset("proxy-monster/proxy-provider-kyc-index", "crypto_payments", split="train")
print(kyc.filter(lambda r: r["idCheck"] == "never")["provider"])
```

## Source and freshness

- **Source of truth:** [github.com/proxy-monster/proxy-data](https://github.com/proxy-monster/proxy-data). This dataset is a mirror, synced automatically on every change.
- **Last checked:** see the `checked` column (ISO date) of each row.
- **Method:** only the provider's own public pages (KYC policy, terms, help center, payment page). No accounts opened, nothing bought, nobody contacted. A rule that only shows inside a dashboard is `not-stated`. Rules change often: check the source link before you rely on a row.
- **Disclosure:** proxy.monster is itself a proxy provider and is included as the first row.

## Columns

**`kyc_index`** (`proxy-kyc-index.csv`)

| Column | Meaning |
|---|---|
| `provider`, `website` | Provider name and home page |
| `idCheck` | `never`, `listed-cases` (the provider names what triggers a check), `always` (every customer, at least for residential), `not-stated` |
| `when` | When the check happens, in the provider's terms |
| `documents` | What is asked for |
| `cryptoId` | ID asked to pay in crypto? `no`, `yes`, `no-crypto` (crypto not accepted), `processor-may` (the crypto processor may run its own check), `not-stated` |
| `kycSource` | Provider page the row is based on |
| `checked` | Date of the check |
| `notes` | Contradictions between pages and other caveats |

**`crypto_payments`** (`crypto-proxy-payments.csv`)

| Column | Meaning |
|---|---|
| `coins` | Coins listed, space-separated tickers |
| `monero` | `native` (paid to the provider's own address), `processor`, `accepted` (listed, method not stated), `no`, `not-listed` |
| `processor` | Crypto payment processor named by the provider |
| `card` | Card payment offered (`yes` / `no`) |
| `cryptoId` | Same values as above |
| `paySource`, `checked`, `notes` | Source page, date, caveats |

## Corrections

Open an issue on [GitHub](https://github.com/proxy-monster/proxy-data/issues) with the provider, the field and a link to the page that shows the change.

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite "proxy.monster" with a link to https://proxy.monster/data/.

```bibtex
@misc{proxymonster_proxy_data,
  author = {proxy.monster},
  title  = {Proxy Provider KYC Index and Crypto Payment Matrix},
  year   = {2026},
  url    = {https://proxy.monster/data/},
  note   = {Mirror of https://github.com/proxy-monster/proxy-data}
}
```
