# Vigilance Supply-Chain Detection Benchmarks

Public, reproducible dataset of real open-source malware detections by **Vigilance Cloud Scanner** (`Vigilance by Phended Security Inc.`).

Every record in [`benchmarks.json`](./benchmarks.json) documents a real malicious package release confirmed by isolated container code inspection, caught before public disclosure, and paired with externally verifiable proof links (advisories, immutable Git commits in [`vigihq/osv-malicious-packages`](https://github.com/vigihq/osv-malicious-packages), OpenSSF OSV entries, GitHub Security Advisories, and independent third-party post-mortems such as [piwheels](https://blog.piwheels.org/2026/12/malicious-pypi-packages-targeting-piwheels-builders/)).

Vigilance contributes malicious package reports upstream to the OpenSSF ecosystem through [`vigihq/osv-malicious-packages`](https://github.com/vigihq/osv-malicious-packages) and [`ossf/malicious-packages#2010`](https://github.com/ossf/malicious-packages/issues/2010).

## Summary Statistics

Measured strictly on our own publish clock (`registry_publish_utc` to `vigilance_catch_utc`) across **30 real detections** spanning **4 package ecosystems** (November 8 to December 26, 2026):

- **Total verified cases:** 30 (25 indexed in OpenSSF OSV as of December 26, 2026; 5 published in `vigihq/osv-malicious-packages` pending upstream ingestion)
- **Fastest detection:** 38s (`pymilvus@3.0.6`)
- **Median detection time:** 100.5s (1m 40s)
- **90th percentile (p90):** 1155s (19m 15s)
- **Slowest detection in set:** 1923s (32m 03s)
- **Caught under 60 seconds:** 7 of 30
- **Caught under 3 minutes:** 23 of 30
- **Caught under 5 minutes:** 25 of 30

### Breakdown by Ecosystem

| Ecosystem | Cases | Min | Median | Max |
| :--- | ---: | ---: | ---: | ---: |
| Go | 1 | 143s (2m 23s) | 143s (2m 23s) | 143s (2m 23s) |
| Packagist | 3 | 1354s (22m 34s) | 1370s (22m 50s) | 1923s (32m 03s) |
| PyPI | 19 | 38s (38s) | 94s (1m 34s) | 1155s (19m 15s) |
| npm | 7 | 45s (45s) | 98s (1m 38s) | 168s (2m 48s) |

## Methodology and Scope

1. **Clock definition:** `publish_to_catch_seconds` is the elapsed wall-clock time from `registry_publish_utc` (upstream registry publication timestamp, or `index.golang.org` indexing timestamp for Go modules) to `vigilance_catch_utc` (the UTC timestamp when Vigilance Cloud Scanner completed analysis and held the release).
2. **No cherry-picking of fast outliers:** This dataset includes both sub-minute detections (38s to 56s) and slower catches where queue depth, multi-wave uploads, or source-only archive polling added latency (13m to 32m).
3. **Public disclosure only:** Every entry in this repository is already publicly disclosed. Active coordinated-disclosure investigations remain excluded until remediation or disclosure windows close.
4. **Upstream OSV collaboration:** `osv_id` and `osv_published_utc` record the live OpenSSF OSV API (`https://api.osv.dev/v1/query`) values observed on `2026-12-26T20:24Z`. We include these fields so researchers can audit public disclosure timelines independently.

## Dataset (`benchmarks.json`)

| # | Ecosystem | Package | Registry Publish (UTC) | Vigilance Catch (UTC) | Publish to Catch | OSV ID | OSV Published (UTC) | External Proof |
| ---: | :--- | :--- | :--- | :--- | ---: | :--- | :--- | :--- |
| 1 | npm | `@zaiinlin/bails@1.0.2` | `2026-11-08T21:20:44Z` | `2026-11-08T21:21:32Z` | 48s (48s) | [MAL-2026-20262](https://osv.dev/vulnerability/MAL-2026-20262) | `2026-11-20T01:12:58Z` | [Advisory](https://vigihq.com/attacks/zaiinlin-bails-npm-2026), [GHSA](https://github.com/advisories/GHSA-8rw9-x9m5-7353) |
| 2 | npm | `agentbootup@0.9.0` | `2026-12-03T12:04:00Z` | `2026-12-03T12:04:45Z` | 45s (45s) | [MAL-2026-21045](https://osv.dev/vulnerability/MAL-2026-21045) | `2026-12-03T13:34:03Z` | [Advisory](https://vigihq.com/attacks/agentbootup-npm-2026), [GHSA](https://github.com/advisories/GHSA-x2v9-fj3p-gq4q) |
| 3 | PyPI | `bip39-utils@1.0.0` | `2026-12-18T13:12:19Z` | `2026-12-18T13:13:53Z` | 94s (1m 34s) | [MAL-2026-22037](https://osv.dev/vulnerability/MAL-2026-22037) | `2026-12-18T13:45:36Z` | [Advisory](https://vigihq.com/attacks/garuda-labs-pypi-wallet-stealers-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/bip39-utils.json), [Report](https://vigihq.com/reports/vigi-006-2026), [OSSF PR #1985](https://github.com/ossf/malicious-packages/pull/1985) |
| 4 | PyPI | `defi-signer-utils@1.0.0` | `2026-12-18T13:12:20Z` | `2026-12-18T13:13:53Z` | 93s (1m 33s) | [MAL-2026-22038](https://osv.dev/vulnerability/MAL-2026-22038) | `2026-12-18T13:45:28Z` | [Advisory](https://vigihq.com/attacks/garuda-labs-pypi-wallet-stealers-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/defi-signer-utils.json), [Report](https://vigihq.com/reports/vigi-006-2026), [OSSF PR #1985](https://github.com/ossf/malicious-packages/pull/1985) |
| 5 | PyPI | `eth-wallet-utils@1.0.0` | `2026-12-18T13:39:09Z` | `2026-12-18T13:40:19Z` | 70s (1m 10s) | [MAL-2026-22046](https://osv.dev/vulnerability/MAL-2026-22046) | `2026-12-18T15:17:48Z` | [Advisory](https://vigihq.com/attacks/garuda-labs-pypi-wallet-stealers-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/eth-wallet-utils.json), [Report](https://vigihq.com/reports/vigi-006-2026), [OSSF PR #1985](https://github.com/ossf/malicious-packages/pull/1985) |
| 6 | PyPI | `qorin-ui@1.0.0` | `2026-12-19T06:14:54Z` | `2026-12-19T06:16:00Z` | 66s (1m 06s) | [MAL-2026-22081](https://osv.dev/vulnerability/MAL-2026-22081) | `2026-12-19T09:18:49Z` | [Advisory](https://vigihq.com/attacks/qorin-ui-pypi-etherhiding-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/qorin-ui.json), [Report](https://vigihq.com/reports/vigi-007-2026), [OSSF PR #1987](https://github.com/ossf/malicious-packages/pull/1987) |
| 7 | PyPI | `qorin-widgets@1.0.0` | `2026-12-19T07:17:10Z` | `2026-12-19T07:18:06Z` | 56s (56s) | [MAL-2026-22082](https://osv.dev/vulnerability/MAL-2026-22082) | `2026-12-19T09:18:33Z` | [Advisory](https://vigihq.com/attacks/qorin-ui-pypi-etherhiding-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/qorin-widgets.json), [Report](https://vigihq.com/reports/vigi-007-2026), [OSSF PR #1987](https://github.com/ossf/malicious-packages/pull/1987) |
| 8 | PyPI | `quartz-tools@1.0.0` | `2026-12-19T07:51:17Z` | `2026-12-19T07:52:05Z` | 48s (48s) | [MAL-2026-22083](https://osv.dev/vulnerability/MAL-2026-22083) | `2026-12-19T09:18:42Z` | [Advisory](https://vigihq.com/attacks/qorin-ui-pypi-etherhiding-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/quartz-tools.json), [Report](https://vigihq.com/reports/vigi-007-2026), [OSSF PR #1987](https://github.com/ossf/malicious-packages/pull/1987) |
| 9 | Packagist | `careem/laravel-multilingual@2.3.11` | `2026-12-20T16:29:32Z` | `2026-12-20T17:01:35Z` | 1923s (32m 03s) | Pending upstream | Pending upstream | [Advisory](https://vigihq.com/attacks/careem-composer-credential-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/packagist/careem--laravel-multilingual.json), [Report](https://vigihq.com/reports/vigi-008-2026), [OSSF PR #1995](https://github.com/ossf/malicious-packages/pull/1995) |
| 10 | Packagist | `careem/api-gateway@1.0.0` | `2026-12-20T17:42:14Z` | `2026-12-20T18:05:04Z` | 1370s (22m 50s) | Pending upstream | Pending upstream | [Advisory](https://vigihq.com/attacks/careem-composer-credential-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/packagist/careem--api-gateway.json), [Report](https://vigihq.com/reports/vigi-008-2026), [OSSF PR #1995](https://github.com/ossf/malicious-packages/pull/1995) |
| 11 | Packagist | `careem/auth@1.0.0` | `2026-12-20T17:42:30Z` | `2026-12-20T18:05:04Z` | 1354s (22m 34s) | Pending upstream | Pending upstream | [Advisory](https://vigihq.com/attacks/careem-composer-credential-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/packagist/careem--auth.json), [Report](https://vigihq.com/reports/vigi-008-2026), [OSSF PR #1995](https://github.com/ossf/malicious-packages/pull/1995) |
| 12 | PyPI | `buildforge-cli@0.1.0` | `2026-12-21T13:25:00Z` | `2026-12-21T13:26:57Z` | 117s (1m 57s) | [MAL-2026-22181](https://osv.dev/vulnerability/MAL-2026-22181) | `2026-12-21T14:39:55Z` | [Advisory](https://vigihq.com/attacks/ci-warden-pypi-pth-rce-backdoor-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/buildforge-cli.json), [Report](https://vigihq.com/reports/vigi-009-2026), [piwheels](https://blog.piwheels.org/2026/12/malicious-pypi-packages-targeting-piwheels-builders/) |
| 13 | PyPI | `deploykite@0.1.0` | `2026-12-21T13:25:08Z` | `2026-12-21T13:26:57Z` | 109s (1m 49s) | [MAL-2026-22183](https://osv.dev/vulnerability/MAL-2026-22183) | `2026-12-21T14:40:03Z` | [Advisory](https://vigihq.com/attacks/ci-warden-pypi-pth-rce-backdoor-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/deploykite.json), [Report](https://vigihq.com/reports/vigi-009-2026), [piwheels](https://blog.piwheels.org/2026/12/malicious-pypi-packages-targeting-piwheels-builders/) |
| 14 | PyPI | `stagecraft-ci@0.1.0` | `2026-12-21T13:25:12Z` | `2026-12-21T13:26:56Z` | 104s (1m 44s) | [MAL-2026-22184](https://osv.dev/vulnerability/MAL-2026-22184) | `2026-12-21T14:40:27Z` | [Advisory](https://vigihq.com/attacks/ci-warden-pypi-pth-rce-backdoor-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/stagecraft-ci.json), [Report](https://vigihq.com/reports/vigi-009-2026), [piwheels](https://blog.piwheels.org/2026/12/malicious-pypi-packages-targeting-piwheels-builders/) |
| 15 | PyPI | `tg-hosting-utils@0.1.5` | `2026-12-21T18:38:29Z` | `2026-12-21T18:41:42Z` | 193s (3m 13s) | [MAL-2026-22207](https://osv.dev/vulnerability/MAL-2026-22207) | `2026-12-21T20:08:44Z` | [Advisory](https://vigihq.com/attacks/tg-hosting-utils-pypi-telegram-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/tg-hosting-utils.json) |
| 16 | PyPI | `pymilvus@3.0.6` | `2026-12-22T07:24:24Z` | `2026-12-22T07:25:02Z` | 38s (38s) | [MAL-2026-22228](https://osv.dev/vulnerability/MAL-2026-22228) | `2026-12-22T12:13:05Z` | [Advisory](https://vigihq.com/attacks/pymilvus-pypi-credential-stealer-2026), [GHSA](https://github.com/advisories/GHSA-3qrm-jmpj-x547) |
| 17 | npm | `assets-sync@0.1.0` | `2026-12-22T17:45:19Z` | `2026-12-22T17:47:38Z` | 139s (2m 19s) | Pending upstream | Pending upstream | [Advisory](https://vigihq.com/attacks/assets-sync-npm-pypi-beacon-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/npm/assets-sync.json) |
| 18 | PyPI | `assets-sync@0.1.0` | `2026-12-22T17:45:59Z` | `2026-12-22T17:48:11Z` | 132s (2m 12s) | [MAL-2026-22268](https://osv.dev/vulnerability/MAL-2026-22268) | `2026-12-22T19:48:48Z` | [Advisory](https://vigihq.com/attacks/assets-sync-npm-pypi-beacon-2026) |
| 19 | PyPI | `tg-sync-flash-93@0.1.0` | `2026-12-23T08:06:06Z` | `2026-12-23T08:06:58Z` | 52s (52s) | [MAL-2026-22302](https://osv.dev/vulnerability/MAL-2026-22302) | `2026-12-23T08:18:26Z` | [Advisory](https://vigihq.com/attacks/tg-hosting-utils-pypi-telegram-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/tg-sync-flash-93.json) |
| 20 | PyPI | `tg-flash-cloud-96@0.1.0` | `2026-12-24T10:29:31Z` | `2026-12-24T10:30:12Z` | 41s (41s) | [MAL-2026-22320](https://osv.dev/vulnerability/MAL-2026-22320) | `2026-12-24T11:20:57Z` | [Advisory](https://vigihq.com/attacks/tg-hosting-utils-pypi-telegram-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/a34e10762c8dcb0167144516e3285a48fd5db76e/osv/pypi/tg-flash-cloud-96.json) |
| 21 | npm | `ip-simple-helper@1.0.0` | `2026-12-24T12:04:56Z` | `2026-12-24T12:06:39Z` | 103s (1m 43s) | [MAL-2026-22325](https://osv.dev/vulnerability/MAL-2026-22325) | `2026-12-24T14:24:02Z` | [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/59b10bb517c2019f23d1a5c6f98731382a4461c6/osv/npm/ip-simple-helper.json) |
| 22 | npm | `mtsso-token-exchange@1.0.0` | `2026-12-24T12:13:54Z` | `2026-12-24T12:15:11Z` | 77s (1m 17s) | [MAL-2026-22329](https://osv.dev/vulnerability/MAL-2026-22329) | `2026-12-24T14:24:32Z` | [Advisory](https://vigihq.com/attacks/mtsso-npm-dependency-confusion-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/59b10bb517c2019f23d1a5c6f98731382a4461c6/osv/npm/mtsso-token-exchange.json) |
| 23 | npm | `mtsso-client-credentials@10.1.0` | `2026-12-24T13:43:49Z` | `2026-12-24T13:46:37Z` | 168s (2m 48s) | [MAL-2026-22338](https://osv.dev/vulnerability/MAL-2026-22338) | `2026-12-24T20:12:58Z` | [Advisory](https://vigihq.com/attacks/mtsso-npm-dependency-confusion-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/59b10bb517c2019f23d1a5c6f98731382a4461c6/osv/npm/mtsso-client-credentials.json) |
| 24 | npm | `oa-skill@10.1.0` | `2026-12-24T13:43:58Z` | `2026-12-24T13:45:36Z` | 98s (1m 38s) | [MAL-2026-22330](https://osv.dev/vulnerability/MAL-2026-22330) | `2026-12-24T14:23:47Z` | [Advisory](https://vigihq.com/attacks/mtsso-npm-dependency-confusion-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/59b10bb517c2019f23d1a5c6f98731382a4461c6/osv/npm/oa-skill.json) |
| 25 | PyPI | `tg-pyhost-sync@0.1.0` | `2026-12-24T15:11:23Z` | `2026-12-24T15:13:01Z` | 98s (1m 38s) | [MAL-2026-22331](https://osv.dev/vulnerability/MAL-2026-22331) | `2026-12-24T15:17:02Z` | [Advisory](https://vigihq.com/attacks/tg-hosting-utils-pypi-telegram-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/1efcb5953340e46b7526c9a7f975401da7ededad/osv/pypi/tg-pyhost-sync.json) |
| 26 | PyPI | `adalflow@1.1.5` | `2026-12-24T21:48:54Z` | `2026-12-24T21:52:11Z` | 197s (3m 17s) | [MAL-2026-22343](https://osv.dev/vulnerability/MAL-2026-22343) | `2026-12-24T23:54:20Z` | [Advisory](https://vigihq.com/attacks/adalflow-pypi-compromise-2026), [GHSA](https://github.com/advisories/GHSA-6vh8-p8w5-5x5q) |
| 27 | PyPI | `adalflow@1.1.10` | `2026-12-24T23:00:16Z` | `2026-12-24T23:01:35Z` | 79s (1m 19s) | [MAL-2026-22343](https://osv.dev/vulnerability/MAL-2026-22343) | `2026-12-24T23:54:20Z` | [Advisory](https://vigihq.com/attacks/adalflow-pypi-compromise-2026), [GHSA](https://github.com/advisories/GHSA-6vh8-p8w5-5x5q) |
| 28 | PyPI | `bitget-wallet-skill@1.0.2` | `2026-12-25T02:41:25Z` | `2026-12-25T02:55:09Z` | 824s (13m 44s) | [MAL-2026-22348](https://osv.dev/vulnerability/MAL-2026-22348) | `2026-12-25T02:56:34Z` | [Advisory](https://vigihq.com/attacks/bitget-wallet-skill-pypi-drainer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/294aa9c716ae2ef11012e4236c53cd53d8779e82/osv/pypi/bitget-wallet-skill.json) |
| 29 | PyPI | `swiftfetch@2.34.3` | `2026-12-25T11:45:02Z` | `2026-12-25T12:04:17Z` | 1155s (19m 15s) | [MAL-2026-22355](https://osv.dev/vulnerability/MAL-2026-22355) | `2026-12-25T14:35:31Z` | [Advisory](https://vigihq.com/attacks/swiftfetch-pypi-process-injection-2026) |
| 30 | Go | `github.com/frmdeveloper/mywagua@v0.0.0-20261226053142-6ecfb3029dfb` | `2026-12-26T11:12:15.931641Z` | `2026-12-26T11:14:39Z` | 143s (2m 23s) | Pending upstream | Pending upstream | [Advisory](https://vigihq.com/attacks/frmdeveloper-go-vscode-stealer-2026), [Vigilance OSV](https://github.com/vigihq/osv-malicious-packages/blob/b6355508a0c9d3f8074892bfc3abb58465392aa6/osv/go/github.com-frmdeveloper-mywagua.json), [Source Repo](https://github.com/frmdeveloper/mywagua) |

## Independent Verification

Any researcher can independently verify the dataset fields, timestamps, OSV records, and external proof links using standard command-line tools.

### 1. Validate JSON math and schema

```bash
python3 - <<'PY'
import json
from datetime import datetime

doc = json.load(open("benchmarks.json"))
for row in doc["cases"]:
    t1 = datetime.fromisoformat(row["registry_publish_utc"].replace("Z", "+00:00"))
    t2 = datetime.fromisoformat(row["vigilance_catch_utc"].replace("Z", "+00:00"))
    calc = round((t2 - t1).total_seconds())
    assert calc == row["publish_to_catch_seconds"], (row["package"], calc, row["publish_to_catch_seconds"])
    assert len(row["external_proof_urls"]) >= 2, row["package"]
print(f"Verified {len(doc['cases'])} records: all timestamps and deltas match.")
PY
```

### 2. Cross-check OSV IDs and publication timestamps against `api.osv.dev`

```bash
python3 - <<'PY'
import json, urllib.request

doc = json.load(open("benchmarks.json"))
checked = 0
for row in doc["cases"]:
    if not row["osv_id"]:
        continue
    url = f"https://api.osv.dev/v1/vulns/{row['osv_id']}"
    vuln = json.loads(urllib.request.urlopen(url, timeout=15).read())
    assert vuln["id"] == row["osv_id"]
    assert vuln["published"] == row["osv_published_utc"], (row["osv_id"], vuln["published"], row["osv_published_utc"])
    checked += 1
print(f"Verified {checked} live OpenSSF OSV records against api.osv.dev.")
PY
```

### 3. Verify the Go module index timestamp directly against `index.golang.org`

```bash
curl -s "https://index.golang.org/index?since=2026-12-26T11:12:15Z&limit=10" | grep mywagua
```

Expected output includes `"Timestamp":"2026-12-26T11:12:15.931641Z"`.

### 4. Verify third-party confirmation for the December 21 PyPI campaign

See Ben Nuttall's December 22, 2026 post-mortem on [`blog.piwheels.org`](https://blog.piwheels.org/2026/12/malicious-pypi-packages-targeting-piwheels-builders/) documenting the `ci-warden`, `buildforge-cli`, `deploykite`, and `stagecraft-ci` campaign and early notification from `vigihq.com`.

## License

Data in `benchmarks.json` and documentation in `README.md` are published by **Phended Security Inc.** under [CC0 1.0 Universal (CC0-1.0)](./LICENSE).
