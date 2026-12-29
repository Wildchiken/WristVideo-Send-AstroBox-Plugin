# 第三方组件

| 组件 | 许可 | 用途 |
|---|---|---|
| [wit-bindgen](https://github.com/bytecodealliance/wit-bindgen) 0.62.0 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | 接 AstroBox 和 WASI 接口 |
| [serde_json](https://crates.io/crates/serde_json) 1 | MIT OR Apache-2.0 | 读写消息 |
| [itoa](https://crates.io/crates/itoa) 1.0.19、[serde_core](https://crates.io/crates/serde_core) 1.0.230、[bitflags](https://crates.io/crates/bitflags) 2.13.2 | MIT OR Apache-2.0 | 上面两个带进来的 |
| [memchr](https://crates.io/crates/memchr) 2.8.4 | Unlicense OR MIT，© 2015 Andrew Gallant | 同上 |
| [zmij](https://crates.io/crates/zmij) 1.0.23 | MIT | 同上 |
| AstroBox 插件接口定义（WIT） | 归 AstralSight Studios | 只用来编译，没有放进仓库 |

Apache-2.0 全文见 [licenses/Apache-2.0.txt](licenses/Apache-2.0.txt)，MIT 全文见 [licenses/MIT.txt](licenses/MIT.txt)。

转换网页（读视频、JPEG 编码、字幕解析）是自己写的，没有用第三方库；读视频靠浏览器自带的能力。
