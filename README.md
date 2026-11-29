# MacDroid release

Download `MacDroid-executor.apk` and `MacDroid-macos-arm64.tar.gz` from the
[latest release](https://github.com/taowen/macdroid-release/releases/latest).
Install the APK on your Android phone. Extract the exporter on Apple Silicon
with the Xcode command-line tools installed.

```sh
MacDroid/bin/macdroid-export delivery \
  --app /System/Applications/Calculator.app
```

Place the app folders and `shared` inside Android's `Download/macdroid`.
Grant shared storage access once. The executor discovers the apps and checks the
resource hashes when one is opened. Export requires no Java or signing key.
The executor currently accepts packages from macOS build `24H232`.

The [Calculator export workflow](.github/workflows/calculator-export.yml) needs
a release tag and the exporter's SHA-256. It downloads and checks that same asset
on each hosted runner and validates the export of its own Calculator and shared
resources. The workflow removes the export in the runner. Results describe macOS
export compatibility. Android runtime support is tracked separately.
