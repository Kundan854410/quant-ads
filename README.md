# QuantAds Exchange

QuantAds Exchange (`ads.quantrinity.in`) is the consent-aware OpenRTB ad server of the Quantrinity ecosystem. It runs real-time server-side auctions, enforces user privacy signals before any bid request leaves the server, routes creator earnings to `QuantPay` payouts, and feeds auction data to `QuantAnalytics` and `Superset` for reporting.

QuantAds Exchange is a fork of [Prebid Server](https://github.com/prebid/prebid-server) and is distributed under the [Apache License 2.0](LICENSE). See [NOTICES.txt](NOTICES.txt) for upstream copyright and attribution.

## Features

- **OpenRTB 2.x auctions.** The `/openrtb2/auction`, `/openrtb2/amp`, and `/openrtb2/video` endpoints accept OpenRTB requests and fan them out to configured bid adapters.
- **Consent-aware by default.** GDPR (TCF v2), US privacy / GPP, and COPPA signals are evaluated per request. Personal data is stripped or the bidder is skipped when consent is missing.
- **QuantID identity.** Operator and publisher access is authenticated through QuantID OIDC (`https://id.quantmail.in/oidc`).
- **QuantPay creator payouts.** Winning-bid revenue attributed to creators is reported to the `QuantPay` API for settlement.
- **QuantAnalytics / Superset reporting.** Auction, bid, and impression events go to `QuantAnalytics`, with dashboards built in `Superset`.

## Ports

| Port | Purpose |
| ---- | ------- |
| 8000 | Public HTTP (auction, cookie sync, status) |
| 6060 | Admin and metrics (keep private) |

## Configuration

Copy the example environment file and fill in values:

```bash
cp .env.quantrinity.example .env
```

You must set a default GDPR value (`PBS_GDPR_DEFAULT_VALUE`). `"1"` applies GDPR when a request carries no regulatory signal; `"0"` does not. QuantAds Exchange recommends `"1"`.

The full list of server options is in the [configuration guide](docs/developers/configuration.md). Environment variables use the upstream `PBS_` prefix.

## Building and running

Build a container image:

```bash
docker build --platform linux/amd64 -t quantads-exchange .
docker run --env-file .env -p 8000:8000 -p 6060:6060 quantads-exchange
```

Or build from source with Go 1.25 or newer (`cgo` must stay enabled, and some modules need `libatomic` at runtime):

```bash
go mod download
./validate.sh
go run .
```

Deploy the `/static` directory with the binary; the server reads it at startup. Confirm the server is up at `http://localhost:8000/status`.

## Development notes

- The Go module path stays `github.com/prebid/prebid-server/v4` so upstream changes merge cleanly. Do not rename imports.
- Format code with `./scripts/format.sh -f true` or `make format`.
- CI for this fork runs in `.github/workflows/quant-ci.yml`. Upstream workflows are kept for reference.
- Bid adapters live in `adapters/`, analytics modules in `analytics/`, and auction modules in `modules/`. The upstream [Prebid Server developer docs](https://docs.prebid.org/prebid-server/developers/add-new-bidder-go.html) describe how to add each.

## License

Apache License 2.0. Copyright 2017 PREBID.ORG, INC, with modifications by Quantrinity. See [LICENSE](LICENSE) and [NOTICES.txt](NOTICES.txt).
