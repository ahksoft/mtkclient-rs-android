# Android / Termux Build

The repo builds a single static-pie aarch64 executable that runs directly in
Termux (or any Android shell with `exec` permission, e.g. as root). No NDK,
no Android SDK, and no external cross-toolchain are required: the musl target
is self-contained and `.cargo/config.toml` points the aarch64 musl target at
the sysroot-provided `rust-lld`.

## Build

```bash
rustup toolchain install nightly --profile minimal \
  --component rustfmt,clippy --target aarch64-unknown-linux-musl
cargo +nightly build --release --target aarch64-unknown-linux-musl \
  --no-default-features
```

Output: `target/aarch64-unknown-linux-musl/release/mtkclient-rs`
(ELF 64-bit AArch64, `static-pie linked`, stripped).

`--no-default-features` disables the `winusb-driver` feature (`wdi-rs` only
compiles on Windows); USB transport still works through the pure-Rust
`nusb` linux_usbfs backend, which also covers `target_os = "android"`.

## Install on device

```bash
adb push target/aarch64-unknown-linux-musl/release/mtkclient-rs /data/local/tmp/
adb shell chmod +x /data/local/tmp/mtkclient-rs
```

In Termux, Android 10+ blocks `exec` of binaries stored in app-writable
storage such as `$HOME`. Copy the binary into the Termux prefix instead:

```bash
termux-setup-storage   # once, if needed
cp /sdcard/Download/mtkclient-rs $PREFIX/bin/mtkclient-rs
chmod +x $PREFIX/bin/mtkclient-rs
```

## USB access

Android exposes MTK BROM/preloader devices at `/dev/bus/usb/*`. Accessing
them requires root (`su` in a rooted device or `adb shell` as root); the
Termux shell user cannot claim USB interfaces by itself.

## Verification

```bash
readelf -h target/aarch64-unknown-linux-musl/release/mtkclient-rs | grep -E 'Type|Machine'
# Type: DYN (Position-Independent Executable file), Machine: AArch64
```
