<div align="center">

<h1>
    <a href="https://github.com/unDefFtr/rinui-rs">
      <picture>
        <source
          media="(prefers-color-scheme: dark)"
          srcset="img/logo-dark.png">
        <img width="175px"
          src="img/logo-light.png"
          alt="rinui-rs Logo">
      </picture>
    </a>
</h1>

<p>
<span>rinui-rs · RinUI 的 Rust 宿主</span>  &emsp;&emsp;
<b>中文</b> | <a href="../README.md">English</a>
</p>

[![Stars](https://img.shields.io/github/stars/unDefFtr/rinui-rs?style=for-the-badge&color=eac54f&label=Stars)](https://github.com/unDefFtr/rinui-rs)
[![Stable](https://img.shields.io/github/v/release/unDefFtr/rinui-rs?label=Latest&color=00c7cc&style=for-the-badge)](https://github.com/unDefFtr/rinui-rs/releases)
[![Open-Source License](https://img.shields.io/github/license/unDefFtr/rinui-rs?label=Open-Source%20License&style=for-the-badge)](https://github.com/unDefFtr/rinui-rs)
[![Downloads](https://img.shields.io/github/downloads/unDefFtr/rinui-rs/total.svg?label=Downloads&color=da8b17&style=for-the-badge)](https://github.com/unDefFtr/rinui-rs/releases)

</div>

`rinui-rs` 让 Rust 应用在 Windows、macOS 和 Linux 上使用 [RinUI](https://github.com/RinLit-233-shiroko/Rin-UI) 的 Fluent 风格 Qt Quick 控件。它通过 CXX-Qt 加载 QML 并运行 Qt 6 事件循环，无需安装 Python 或 PySide6。

- [`rinui-host`](../crates/rinui-host/) 将 QML 控件、主题、图标和翻译内嵌为 Qt 资源，开发时也可从文件系统加载 QML。
- [`rinui-platform`](../crates/rinui-platform/) 管理应用配置和平台设置，不依赖 Qt。
- [`rinui-gallery`](../examples/gallery/) 通过交互式控件示例和图标库展示 Rust 宿主的用法。

Rust 接入指南和 QML 组件说明见 [rinui-rs 文档](https://rinui-rs.undef.work/)。

![RinUI Gallery 首页](./img/shot_1.png)

<details>
<summary>更多 Gallery 截图</summary>

以下截图来自 RinUI Gallery，展示了 `rinui-rs` 与上游共用的 QML 控件。

![Fluent 图标搜索](./img/img_1.png)
![ColorPicker 控件示例](./img/img_2.png)
![Gallery 深色模式](./img/img_3.png)
![rinui-rs 文档与 Gallery 概览](./img/img.png)

</details>

## 🪄 使用方法

构建需要 Rust（MSRV `1.88`）、C++ 工具链，以及包含 `Qt5Compat` 和 `QtShaderTools` 的 Qt 6。若 Qt 6 的 `qmake` 不在 `PATH` 中，请设置 `QMAKE` 指向它。

- **Windows**：MSVC Build Tools 2022 和 Rust MSVC 工具链。
- **macOS**：Xcode Command Line Tools。Apple Silicon + Xcode 26 搭配 Qt `< 6.11.1` 时，还需设置 `CXXFLAGS="-include arm_acle.h"`。
- **Linux**：GCC/Clang、Qt 所需的 X11/Wayland 开发依赖，以及用于链接的 `lld`（或 `gold`/`mold`）。

克隆仓库及上游子模块，然后运行 Gallery：

```bash
git clone --recurse-submodules https://github.com/unDefFtr/rinui-rs
cd rinui-rs
cargo run -p rinui-gallery

# 开发模式：每次启动从 upstream/Rin-UI 加载 QML
cargo run -p rinui-gallery -- --dev
```

已有仓库可通过 `git submodule update --init --recursive` 初始化子模块。

在你的 QML 文件中导入 RinUI：

```qmllang
import RinUI
```

在应用的 `[dependencies]` 中添加 `rinui-host = "0.1.0-alpha.2"`。crate 内置原生桥接代码和上游 QML，构建应用无需克隆子模块。Rust 加载 QML 的方式如下。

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

接入方式可参考 [Gallery 宿主](../examples/gallery/src/main.rs)和[引擎配置示例](../crates/rinui-host/examples/engine_config_demo.rs)。macOS 上 Gallery 默认使用 QML 自绘窗口控件，传入 `--upstream-mac-frame` 可启用原生标题栏。

测试与发布构建：

```bash
cargo test --workspace
cargo build --release -p rinui-gallery
```

桌面打包脚本：[macOS](../scripts/package_macos.sh)、[Windows](../scripts/package_windows.ps1)、[MSIX](../scripts/package_msix.ps1)、[Linux](../scripts/package_linux.sh)。

## 参与贡献

`rinui-rs` 目前处于 Alpha 阶段，欢迎[反馈问题](https://github.com/unDefFtr/rinui-rs/issues)或[提交代码](https://github.com/unDefFtr/rinui-rs/pulls)。

## 🙌 致谢

- [RinUI](https://github.com/RinLit-233-shiroko/Rin-UI) 提供 QML 组件、主题和 Gallery 示例，本仓库通过 `upstream/Rin-UI` 子模块固定其版本。
- [Gallery 横幅插画（Pixiv）](https://www.pixiv.net/artworks/125975786)
- [Qt Quick](https://www.qt.io/)
- [CXX-Qt](https://github.com/KDAB/cxx-qt)
- [Fluent Design System](https://fluent2.microsoft.design/)
- [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons/)
- [WinUI 3 Gallery](https://github.com/microsoft/WinUI-Gallery)

## 📜 许可证

`rinui-rs` 采用 [MIT 许可证](../LICENSE)。

上游 RinUI 及沿用的文档和图片版权归 RinLit 所有（© 2025）。第三方许可见 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。
