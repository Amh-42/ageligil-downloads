<div align="center">

<img src=".github/banner.svg" alt="Ageligil Downloads: Signed Android install files for the Ageligil apps" width="100%">

<h3>Signed Android apps for Ageligil, while they wait for the Play Store.</h3>

<p>
<a href="#the-apps">The apps</a> · 
<a href="#check-a-download">Check a download</a> · 
<a href="#license">License</a>
</p>

<p>
<img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square" alt="Platform: Android">
<img src="https://img.shields.io/badge/Contents-release%20files-E5322D?style=flat-square" alt="Contents: release files">
<img src="https://img.shields.io/badge/licence-all%20rights%20reserved-555555?style=flat-square" alt="licence: all rights reserved">
</p>

</div>

---

**Get the apps from [ageligil.com/download](https://ageligil.com/download).** That page explains which app is for you and how to install it. This repository only holds the release files.

## The apps

| App | For | File |
|---|---|---|
| Ageligil | everyone who orders food | `ageligil.apk` |
| Ageligil Business | restaurants, cafés and their staff | `ageligil-business.apk` |
| Ageligil Rider | Ageligil delivery riders | `ageligil-rider.apk` |

Files are attached to each [release](https://github.com/Amh-42/ageligil-downloads/releases).

## Check a download

Every file is signed by Ageligil. Signing certificate SHA-256:

```
a1827efbadd1e3c0d491cf09789226062e6cf0d1a1b5934c504b2c5525cce5ab
```

Each release also lists the files' checksums in `SHA256SUMS.txt`:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
apksigner verify --print-certs ageligil.apk
```

## License

All rights reserved © Anwar Misbah. See [LICENSE.md](LICENSE.md).

<div align="center">
<br>
<sub>Download · Verify · Install</sub>
</div>
