# Sharbh Scoop Bucket

* **Author:** Sarvex Jatasra (`@sarvex`)
* **Status:** Active
* **Standard:** ASD-STE100 Issue 9

This repository hosts official Scoop manifests for the Sharbh Trinity on Windows (`x86_64` and `arm64`): [Sharbh](https://github.com/SharbhDev/sharbh), [Shulni](https://github.com/SharbhDev/shulni), and [Prangri](https://github.com/SharbhDev/prangri).

## Install

Add the bucket:

```powershell
scoop bucket add sharbh https://github.com/SharbhDev/scoop-bucket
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

## Verify Releases

Each GitHub release includes `SHA256SUMS`, `SHA256SUMS.sig`, and GitHub build-provenance attestations.

Verify the checksum signature with OpenSSH and `.srx/allowed_signers` from `SharbhDev/sharbh`. Use principal `sarvex@sharbh`, `sarvex@shulni`, or `sarvex@prangri`:

```powershell
Get-Content SHA256SUMS -Raw | ssh-keygen -Y verify -f allowed_signers -I sarvex@sharbh -n file -s SHA256SUMS.sig
```

Verify the GitHub SLSA provenance attestation:

```powershell
gh attestation verify <file> --owner SharbhDev
```

## Maintainer Sync

Run the pure-Rust sync command from `SharbhDev/sharbh` after each release:

```powershell
cargo xtask release publish-taps --repo <sharbh|shulni|prangri> --tag <v...>
```

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
