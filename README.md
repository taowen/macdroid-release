# MacDroid release

The macOS ARM64 release asset contains the prebuilt MacDroid exporter. Extract it
on Apple Silicon with the Xcode command-line tools and Java 21 installed, set
`MACDROID_KEYSTORE_PASSWORD`, and run the exporter with the keystore for your
Android host.

```sh
MacDroid/bin/macdroid-export delivery \
  --app /System/Applications/Calculator.app \
  --keystore /path/to/signing.p12 --key-alias macdroid
```

The [Calculator export workflow](.github/workflows/calculator-export.yml) needs
a release tag and the exporter's SHA-256. It downloads and checks that same asset
on each hosted runner and validates the signed export of its own Calculator and
shared resources. The workflow uses an ephemeral signing key and removes the
export in the runner. Results describe macOS export compatibility. Android
runtime support is tracked separately.
