# MacDroid release

Download `MacDroid-executor.apk` and `MacDroid-macos-arm64.tar.gz` from the
[latest release](https://github.com/taowen/macdroid-release/releases/latest).
Install the APK on your Android phone. Extract the exporter on Apple Silicon
with the Xcode command-line tools installed.

```sh
MacDroid/bin/macdroid-export delivery \
  --app /System/Applications/Calculator.app
```

Copy `delivery` into Android's Download directory and select the folder in the
executor. The first verified import pairs the phone with the exporter's identity.
Back up `~/.config/macdroid/export-identity.pem` to preserve that pairing across
Macs. The executor currently supports resources exported from macOS build `24H232`.

The [Calculator export workflow](.github/workflows/calculator-export.yml) needs
a release tag and the exporter's SHA-256. It downloads and checks that same asset
on each hosted runner and validates the signed export of its own Calculator and
shared resources. The workflow uses an ephemeral export identity and removes the
export in the runner. Results describe macOS export compatibility. Android
runtime support is tracked separately.
