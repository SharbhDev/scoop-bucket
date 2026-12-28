# Sharbh Scoop Bucket

* **Author:** Sarvex Jatasra (`@sarvex`)
* **Status:** Active
* **Standard:** ASD-STE100 Issue 9

This repository hosts official Scoop manifests on Windows (`x86_64` and `arm64`) for [Sharbh](https://github.com/Tantrh/sharbh), [Shulni](https://github.com/Tantrh/shulni), [Prangri](https://github.com/Tantrh/prangri), [Mandrh](https://github.com/Tantrh/mandrh), [Gateway](https://github.com/Tantrh/gateway), [Hub](https://github.com/Tantrh/hub), and [CageBench](https://github.com/Tantrh/cagebench).

## Install

Add the bucket:

```powershell
scoop bucket add sharbh https://github.com/Tantrh/scoop-bucket
```

Install Sharbh (stable channel):

```powershell
scoop install sharbh/sharbh
```

Install Sharbh (alpha channel):

```powershell
scoop install sharbh/sharbh-alpha
```

Install Shulni:

```powershell
scoop install sharbh/shulni
```

Install Prangri (stable channel):

```powershell
scoop install sharbh/prangri
```

Install Prangri (alpha channel):

```powershell
scoop install sharbh/prangri-alpha
```

Install Mandrh (stable channel):

```powershell
scoop install sharbh/mandrh
```

Install Mandrh (alpha channel):

```powershell
scoop install sharbh/mandrh-alpha
```

Install Gateway:

```powershell
scoop install sharbh/srx-gateway
```

Install Hub (stable channel):

```powershell
scoop install sharbh/srx-hub
```

Install Hub (alpha channel):

```powershell
scoop install sharbh/srx-hub-alpha
```

Install CageBench (stable channel):

```powershell
scoop install sharbh/cagebench
```

Install CageBench (alpha channel):

```powershell
scoop install sharbh/cagebench-alpha
```

## Verify Releases

Each GitHub release includes `SHA256SUMS`, `SHA256SUMS.sig`, and GitHub build-provenance attestations.

Verify the checksum signature with OpenSSH and `.srx/allowed_signers` from `Tantrh/sharbh`. Use principal `sarvex@sharbh`, `sarvex@shulni`, `sarvex@prangri`, `sarvex@mandrh`, `sarvex@gateway`, `sarvex@hub`, or `sarvex@cagebench`:

```powershell
Get-Content SHA256SUMS -Raw | ssh-keygen -Y verify -f allowed_signers -I sarvex@sharbh -n file -s SHA256SUMS.sig
```

Verify the GitHub SLSA provenance attestation:

```powershell
gh attestation verify <file> --owner Tantrh
```

## Maintainer Sync

Run the pure-Rust sync command from `Tantrh/sharbh` after each release:

```powershell
cargo xtask release publish-taps --repo <sharbh|shulni|prangri|mandrh|gateway|hub|cagebench> --tag <v...>
```

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
