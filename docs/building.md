# Building tuig

## Prerequisites

- Rust, installed with rustup. The toolchain must support edition 2024.
- curl, tar, and a network connection for the first build.
- Linux on x86_64 or aarch64, or macOS on aarch64. Intel Macs and Windows are not supported.
- Only to build the native library from source: git and zig 0.17.1 on `PATH`. The script checks zig against
  OpenTUI's `.zig-version` and stops on a mismatch.
- On macOS, the Xcode command line tools. OpenTUI's build reads the macOS SDK.
- For release packages on Linux, `cargo-zigbuild` (`cargo install --locked cargo-zigbuild`).

tuig talks to the GitHub API with `ureq` and rustls. rustls uses `ring`, which compiles a few C and assembly files with the C compiler that Cargo finds. `cargo-zigbuild` supplies `zig cc` for that. The build needs no cmake and no system TLS library. Certificates come from the bundled `webpki-roots`, so a GitHub Enterprise host with a private certificate authority falls back to `gh`.

The script builds with `-Dvideo=false`, so the native library has no FFmpeg and no video support. tuig does not use video. The script fails if `libopentui.a` holds `avcodec_` or `avformat_` symbols.

The `opentui-sys` crate declares the license `MIT AND LGPL-2.1-or-later`. The LGPL part covers FFmpeg. Our static build has no FFmpeg, so only the MIT part and the non-FFmpeg notices apply (Yoga, zlib, gdtoa, and the Zig compiler-rt and LLVM runtime). The notices are in `licenses/`.

## Build

Run both commands in the repository root:

```sh
scripts/build-opentui-native.sh
cargo build
```

The script downloads the prebuilt native library for the pinned version from this repository's
`opentui-native-v<version>` prerelease, checks its SHA-256 sum, and installs `libopentui.a` and `opentui.h` in
`.opentui-native/lib`. This takes a few seconds. Later runs exit at once while the pinned version is unchanged.

If the prerelease has no asset for the host, or `OPENTUI_NATIVE_FROM_SOURCE=1` is set, the script fetches the OpenTUI
tag into `.opentui-native/src` and builds the library with zig instead. That takes about 3 to 5 minutes.

`.github/workflows/native.yml` builds the assets. It runs when `Cargo.toml` or the script changes on `main`, and on
manual dispatch, and skips platforms that already have an asset. The prerelease stays out of `/releases/latest`, which
`tuig update` reads. OpenTUI's own release zips are not used because their `libopentui.a` includes FFmpeg.
The `opentui-sys` crate from crates.io does not ship the native library, so this step stays.
`.cargo/config.toml` sets `OPENTUI_LIB_DIR` to that directory, so Cargo needs no other setup when you run it in
the repository root. To link another library build, set `OPENTUI_LIB_DIR` to an absolute path. The environment wins over the config.

Set `OPENTUI_CACHE_DIR` to put the cache somewhere else. Then also set `OPENTUI_LIB_DIR` to `$OPENTUI_CACHE_DIR/lib`
when you run Cargo.

## How the pin works

The `version` of the `opentui` entry in `[workspace.dependencies]` in `Cargo.toml` is the only place that names the
OpenTUI version. It is an exact pin (`=x.y.z`) of the crates.io release. The script reads it from there and builds the
native library from the git tag `vx.y.z`, so the Rust crates and the native library cannot differ. As a second check,
`opentui-sys` hashes `opentui.h` from the native library and fails the build if it differs from the header its bindings
were generated from.

## Bump OpenTUI

1. Replace the `version` in `[workspace.dependencies]` in `Cargo.toml` with the new release, for example `=0.9.8`.
2. Run `cargo update -p opentui`.
3. Run `OPENTUI_NATIVE_FROM_SOURCE=1 scripts/build-opentui-native.sh`. It builds the library and checks the zig
   version the new release needs. If that changed, update `ZIG_VERSION` in `ci.yml`, `native.yml` and `release.yml`.
   Until the change reaches `main` and `native.yml` publishes the new assets, CI builds the library from source.
4. Run `cargo clippy --all-targets -- -D warnings` and `cargo test`.

## ICU4X data

`tuig-ui-model` sorts file names with the ICU4X root collator. `.cargo/config.toml` sets `ICU4X_DATA_DIR` to
`icu4x_data`, a baked data module for the root collation only. The `icu_*_data` crates include it in place of their
bundled data for every locale, which makes the release binary about 0.65 MB smaller (the directory is 1.8 MB of source).

To regenerate it after an `icu_collator` update, run `cargo install icu4x-datagen --version <version in Cargo.lock>`
and then `scripts/gen-icu4x-data.sh`. The script lists the data markers by name, because `--markers-for-bin` misses
the normalizer and fallback markers. If a build fails with "cannot find macro `impl_..._v1`", add that marker to the
script. `cargo test -p tuig-ui-model --test name_sort` fails when the root data is missing.

## Release package

```sh
scripts/package.sh
```

The script builds the native library, builds `tuig` with `cargo build --release --locked`, and writes
`dist/tuig-<version>-<platform>.tar.gz` and a `.sha256` file. The platform is the host: `x86_64-linux`,
`aarch64-linux` or `aarch64-macos`. The version comes from `[workspace.package]` in `Cargo.toml`, the value that also gives
`tuig --version`. The archive holds one directory with `tuig`, `LICENSE`, `README.md` and `licenses/`. The script
fixes the owner, file order and time stamps, so the same inputs give the same archive. It needs `sha256sum` or
`shasum`, and GNU or BSD tar.

OpenTUI is linked statically from `libopentui.a`. The binary needs no `OPENTUI_LIB_DIR` and no shared OpenTUI library.
The script checks this with `ldd` on Linux and `otool -L` on macOS. On macOS the `opentui-sys` build script links the
system frameworks and libraries that the archive needs (AppKit, Foundation, ImageIO, CoreFoundation, CoreAudio,
AudioToolbox, VideoToolbox, CoreMedia, CoreVideo, CoreServices, QuartzCore, libc++ and libobjc).
The release profile in `Cargo.toml` uses thin LTO and `strip = "symbols"`. It keeps `panic = "unwind"`
so the terminal restores on a panic.

### Supported platforms

| Platform        | Built on           | Minimum system |
| --------------- | ------------------ | -------------- |
| `x86_64-linux`  | `ubuntu-24.04`     | glibc 2.17     |
| `aarch64-linux` | `ubuntu-24.04-arm` | glibc 2.17     |
| `aarch64-macos` | `macos-15`         | macOS 13       |

Linux binaries link through `cargo-zigbuild` with the target `<triple>.2.17`, and the native library is built for
`<arch>-linux-gnu.2.17`. The runner image does not set the glibc floor. After the build, `package.sh` reads the highest
`GLIBC_` symbol version with `objdump -T` and fails if it is above 2.17. Set `TUIG_PLAIN_CARGO=1` for a plain `cargo
build` that needs no `cargo-zigbuild` and skips the check. That binary needs the glibc of the build host.

macOS builds use `MACOSX_DEPLOYMENT_TARGET=13.0`, equal to the zig target of the native library. Windows is not packaged:
`opentui-sys` links `opentui.dll` there, so the package would need to ship the DLL.

### Release job

`.github/workflows/release.yml` runs a `rust-package` job for each platform after it creates the GitHub release. Each job
runs `scripts/package.sh` and uploads the archive and its `.sha256` file with `gh release upload`. The zig version
(`ZIG_VERSION`) is set at the top of `release.yml`, `ci.yml` and `native.yml`. It must equal `.zig-version` of the
pinned OpenTUI version. On pushes to `main`, `ci.yml` builds the same Linux package as a CI artifact. Pull requests
skip that build.

`tuig update` downloads the archive of the latest GitHub release (`package_url` in `tuig-cli/src/update.rs`), checks the
SHA-256 sum, runs the new binary with `--version` and requires the output `tuig <version>` of that release, and replaces
the running executable. `current_platform` picks the asset for the host. The sum finds a damaged download. It does not
prove who published the archive.
