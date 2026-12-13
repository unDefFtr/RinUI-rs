<div align="center">

<h1>
    <a href="https://github.com/unDefFtr/rinui-rs">
      <picture>
        <source
          media="(prefers-color-scheme: dark)"
          srcset="docs/img/logo-dark.png">
        <img width="175px"
          src="docs/img/logo-light.png"
          alt="rinui-rs Logo">
      </picture>
    </a>
</h1>

<p>
<span>rinui-rs · A Rust host for RinUI</span>  &emsp;&emsp;
<b>English</b> | <a href="./docs/README_zhCN.MD">中文</a>
</p>

[![Stars](https://img.shields.io/github/stars/unDefFtr/rinui-rs?style=for-the-badge&color=eac54f&label=Stars)](https://github.com/unDefFtr/rinui-rs)
[![Stable](https://img.shields.io/github/v/release/unDefFtr/rinui-rs?label=Latest&color=00c7cc&style=for-the-badge)](https://github.com/unDefFtr/rinui-rs/releases)
[![Open-Source License](https://img.shields.io/github/license/unDefFtr/rinui-rs?label=Open-Source%20License&style=for-the-badge)](https://github.com/unDefFtr/rinui-rs)
[![Downloads](https://img.shields.io/github/downloads/unDefFtr/rinui-rs/total.svg?label=Downloads&color=da8b17&style=for-the-badge)](https://github.com/unDefFtr/rinui-rs/releases)

</div>

`rinui-rs` lets Rust applications use [RinUI](https://github.com/RinLit-233-shiroko/Rin-UI)'s Fluent-style Qt Quick controls on Windows, macOS, and Linux. It uses CXX-Qt to load QML and run the Qt 6 event loop without Python or PySide6.

- [`rinui-host`](./crates/rinui-host/) embeds QML controls, themes, icons, and translations as Qt resources. During development, it can load QML from the filesystem.
- [`rinui-platform`](./crates/rinui-platform/) manages application configuration and platform settings without a Qt dependency.
- [`rinui-gallery`](./examples/gallery/) demonstrates the Rust host with interactive control samples and an icon browser.

See the [rinui-rs documentation](https://rinui-rs.undef.work/) for Rust integration guides and the QML component reference.

![RinUI Gallery home](./docs/img/en/shot_1.png)

<details>
<summary>More Gallery screenshots</summary>

These screenshots from RinUI Gallery show the QML controls shared with `rinui-rs`.

![Fluent icon search](./docs/img/en/img_1.png)
![ColorPicker sample](./docs/img/en/img_2.png)
![Gallery in dark mode](./docs/img/en/img_3.png)
![rinui-rs documentation and Gallery overview](./docs/img/en/img.png)

</details>

## 🪄 Usage

Build with Rust (MSRV `1.88`), a C++ toolchain, and Qt 6 with `Qt5Compat` and `QtShaderTools`. Set `QMAKE` to your Qt 6 `qmake` executable if it is not on `PATH`.

- **Windows**: MSVC Build Tools 2022 and the Rust MSVC toolchain.
- **macOS**: Xcode Command Line Tools. Apple Silicon with Xcode 26 and Qt `< 6.11.1` also requires `CXXFLAGS="-include arm_acle.h"`.
- **Linux**: GCC/Clang, Qt's X11/Wayland development dependencies, and `lld` (or `gold`/`mold`) for linking.

Clone the repository with its upstream submodule, then run the Gallery:

```bash
git clone --recurse-submodules https://github.com/unDefFtr/rinui-rs
cd rinui-rs
cargo run -p rinui-gallery

# Developer mode: load QML from upstream/Rin-UI on each launch
cargo run -p rinui-gallery -- --dev
```

For an existing checkout, initialize the submodule with `git submodule update --init --recursive`.

Import RinUI in your QML file:

```qmllang
import RinUI
```

Add `rinui-host = "0.1.0-alpha.2"` to your application's `[dependencies]`. The crate bundles the native bridges and upstream QML, so applications can build without cloning the submodule. Use it to load your QML from Rust.

```rust
use rinui_host::{HostConfig, QmlSource, RinUIHost};
use std::process::ExitCode;

fn run() -> Result<i32, Box<dyn std::error::Error>> {
    let mut host = RinUIHost::new(HostConfig::default())?;
    host.load(&QmlSource::File("/path/to/your/file.qml".into()))?;
    Ok(host.exec())
}

fn main() -> ExitCode {
    match run() {
        Ok(code) => ExitCode::from((code & 0xFF) as u8),
        Err(err) => {
            eprintln!("error: {err}");
            ExitCode::FAILURE
        }
    }
}
```

See the [Gallery host](./examples/gallery/src/main.rs) and [engine configuration example](./crates/rinui-host/examples/engine_config_demo.rs) for integration details. On macOS, the Gallery uses QML window controls by default; pass `--upstream-mac-frame` to opt into the native titlebar.

To test and build a release:

```bash
cargo test --workspace
cargo build --release -p rinui-gallery
```

Desktop packaging scripts are available for [macOS](./scripts/package_macos.sh), [Windows](./scripts/package_windows.ps1), [MSIX](./scripts/package_msix.ps1), and [Linux](./scripts/package_linux.sh).

## Contributing

`rinui-rs` is in alpha. We welcome [issue reports](https://github.com/unDefFtr/rinui-rs/issues) and [pull requests](https://github.com/unDefFtr/rinui-rs/pulls).

## 🙌 Acknowledgements

- [RinUI](https://github.com/RinLit-233-shiroko/Rin-UI) provides the QML components, themes, and Gallery examples through the pinned `upstream/Rin-UI` submodule.
- [Gallery banner artwork on Pixiv](https://www.pixiv.net/artworks/125975786)
- [Qt Quick](https://www.qt.io/)
- [CXX-Qt](https://github.com/KDAB/cxx-qt)
- [Fluent Design System](https://fluent2.microsoft.design/)
- [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons/)
- [WinUI 3 Gallery](https://github.com/microsoft/WinUI-Gallery)

## 📜 License

`rinui-rs` is licensed under the [MIT License](./LICENSE).

RinUI and the reused documentation and images are copyright © 2025 RinLit. See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for third-party licenses.
