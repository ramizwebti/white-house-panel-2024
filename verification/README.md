# File verification

The original records are preserved at the Internet Archive addresses listed in [sources.json](../sources.json). This index and its media files can be checked against a DigiCert timestamp issued on December 11, 2026 at 23:33:49 UTC.

From the repository root, run the following commands on macOS.

```sh
shasum -a 256 -c verification/SHA256SUMS
openssl ts -verify -data verification/SHA256SUMS -in verification/timestamp.tsr -CAfile /etc/ssl/cert.pem -untrusted verification/chain.pem
```

Use your operating system’s trusted root certificate bundle if its path differs. The timestamp ties the 17 listed files to their preservation date. Check publisher attribution and the original post dates directly in the linked Wayback captures.
