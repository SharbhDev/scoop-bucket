# Sharbh Scoop Bucket

* **Author:** Sarvex Jatasra (`@sarvex`)
* **Status:** Active
* **Standard:** ASD-STE100 Issue 9

This repository hosts official Scoop manifests for [Sharbh](https://github.com/SharbhDev/sharbh) on Windows.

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

## Verify Releases

Each GitHub release includes `SHA256SUMS`, `SHA256SUMS.sig`, and GitHub build-provenance attestations.

Verify the checksum signature with OpenSSH and `.srx/allowed_signers` from `SharbhDev/sharbh`:

```powershell
Get-Content SHA256SUMS -Raw | ssh-keygen -Y verify -f allowed_signers -I sarvex@sharbh -n file -s SHA256SUMS.sig
```

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
