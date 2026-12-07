# Upstream update report

Generated: `2026-12-07T13:18:36+00:00`

## Summary

- Changed sources: 30
- Failures: 0
- Warnings: 1

## Changes

| Source | Old SHA-256 | New SHA-256 | Old rules | New rules |
|---|---|---|---:|---:|
| `test` | `57a9b902ab3d` | `19c9272be350` | 61 | 62 |
| `openai` | `19d194277b7e` | `86b952c61943` | 22 | 28 |
| `github` | `e1c015908fae` | `d13336c90dca` | 64 | 66 |
| `x` | `e1b7735ec2af` | `a6d05e864cb8` | 27 | 28 |
| `facebook` | `f4bc4d117521` | `7bf95664c32f` | 396 | 397 |
| `amazon` | `019a5004d9d2` | `f9792964fd2e` | 246 | 247 |
| `apple` | `d59fa9ff98d7` | `3e3c15a915ed` | 1792 | 1673 |
| `bing` | `76e566bc13d2` | `6b001003152c` | 40 | 41 |
| `microsoft` | `a085037143f2` | `b933e71e4c7c` | 748 | 760 |
| `google-domain` | `f639665a2c02` | `dcb37adbcad0` | 1071 | 1079 |
| `google-ip` | `a0bbf374cbaa` | `19163d3a9e50` | 8059 | 6788 |
| `bybit` | `6638edd2c012` | `05ec68924074` | 16 | 22 |
| `tiktok` | `80ae73c96756` | `408348fbea47` | 36 | 40 |
| `netflix-domain` | `4cf3bf6f2b28` | `8df5a0903503` | 24 | 24 |
| `netflix-ip` | `4f8f67135cbb` | `409cee1a04e6` | 114 | 122 |
| `disney` | `8931d356f6fd` | `a116bc6b8b5d` | 224 | 224 |
| `spotify` | `f3e69f940cac` | `385c642d4b57` | 28 | 28 |
| `blizzard` | `a3abfb91bb72` | `0ccab4f1bb94` | 62 | 62 |
| `global` | `d82b216fde0b` | `6dbfdc192937` | 35028 | 35278 |
| `private-domain` | `10918636e35f` | `7f396a73bf5c` | 130 | 132 |
| `china-domain` | `6e658ba9a13e` | `f03c301bc6ef` | 111197 | 110177 |
| `china-ip` | `c00d29de109f` | `97f98f375226` | 9651 | 5402 |
| `category-ads-all` | `d2490d5d7147` | `dc615eda5cdf` | 910 | 911 |
| `connectivity-check` | `90d6616b58e9` | `f233a6decd94` | 27 | 28 |
| `dropbox` | `6e96f161ed76` | `0b79496b3fb1` | 16 | 25 |
| `paypal` | `3add0df2f1db` | `3b13b6dfcb94` | 245 | 245 |
| `cloudflare` | `adbbffbb8658` | `e9e9928f3b95` | 76 | 76 |
| `speedtest` | `53be15388001` | `f86908217750` | 13 | 20 |
| `academic-cn` | `7aa772c67ebc` | `736ef8824fc1` | 96 | 96 |
| `category-scholar-!cn` | `37bbeece0e2d` | `ba554937ac0e` | 476 | 466 |

## Warnings requiring review

- `china-ip`: rule count shrank from 9651 to 5402

## Review checklist

- Inspect every changed rule file; do not approve based only on counts.
- Confirm unexpected deletions, policy-like entries, and major size changes.
- CI must compile MRS files and validate all generated configurations before merge.
