# Bisection Keys

在线浏览源码：<a href="https://repo.calcit-lang.org/calcit-viewer/?repo=calcit-lang/bisection-key" target="_blank" rel="noopener noreferrer">Calcit Viewer</a>。

排序键生成算法，类似 [fractional indexing](https://observablehq.com/@dgreensp/implementing-fractional-indexing)。
历史边界参考：[ClojureScript 实现](https://github.com/Cumulo/bisection-key.cljs)；实验性 [Rust 实现](https://github.com/Cumulo/bisection-key.rs)。

## 对使用者的影响

当前候选模块 **0.0.74** 配对正式 Calcit / `@calcit/procs` **0.74.4**，已移除对 `calcit.std` 的依赖，成为零外部依赖的纯 Static Core 库（`bisection-key.core` 与 `bisection-key.util` 全部 41 个定义通过 `--static-core` 检查，可在 Native、JS 与 WASM/WASI 中直接使用）。
- `bisection-key.core/str-nth` 直接基于 `&str:nth` 实现负索引与越界保护，不再引入运行期 `number?` 谓词，使 `bisection-key.core` / `bisection-key.util` 与默认入口均通过 `--static-core`。
- `bisection-key.main/compare-random-ids` 改用纯确定性 LCG 步进，移除了仅用于演示的 `calcit.std.rand` 依赖，模块不再依赖 native dylib。
- 附着测试通过 `calcit test --backend native,js,wasm --require-match` 在 Native、JS 与 WASM 上同步验证。
排序键、base65 字符集、Unicode 标量计数和公开签名保持；已有排序数据无需改写。字符串与 Map 参数由静态签名检查，重复的运行时类型断言已移除，绕过 Calcit 类型检查直接调用生成的 JS 时，错误输入的报错方式可能变化；键顺序及存在性断言保留。WASM 类型谓词探针保留反射警告，`--deny-migration-warnings` 会阻断对这些探针的检查。
仍使用 0.34.1 的消费者可保留已发布 0.0.42；仍使用 0.32.1 的消费者可保留已发布 0.0.40，0.34.0 的消费者可保留已发布 0.0.41；不混用 CLI 与 JS runtime。
已发布的 0.0.48 tag 配对 Calcit 0.43.0；请按所选 tag 的依赖配置使用相应工具链。

0.43.0 规范化类型名。现有 String、Number、Option 合同保持，原生、JS 与 WASM 测试覆盖相同的排序和探针行为。
当前源码零外部 Calcit 依赖，配对 Calcit 0.74.4。

## 使用

```cirru
bisection-key.core/bisect |a |b
```

字符集为 base65：

```text
+-/0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz
```

`a` 与 `a+` 之间无法再插入键，当前实现不应生成以 `+` 结尾的键。
`+` 是最小可见值；连续 `z` 构成上界方向，两端仍需留意原算法边界。

## 开发与验证

使用 Node.js 24、Yarn 4.18.0、Calcit 0.74.4。项目只使用 `calcit.cirru`、`deps.cirru`。
`caps` 是独立发行的包管理器；先准备 Rust/Cargo，再安装与 CI 匹配的版本：`cargo install calcit-caps --version 0.1.2 --locked`。CI 由 setup action 安装同版二进制。

```sh
caps --strict --ci
yarn install --immutable
caps verify --toolchain
calcit calcit.cirru --check-only --all-defs --include-tests
calcit calcit.cirru --check-only --ns bisection-key.core --ns bisection-key.util --static-core
calcit calcit.cirru --entry default --check-only --static-core
calcit calcit.cirru --entry test --check-only
calcit calcit.cirru fix --workflow strict --verify
calcit calcit.cirru --entry test --check-only --ns bisection-key.core --ns bisection-key.util --summary-only --format json
calcit calcit.cirru test --backend native,js,wasm --require-match
yarn test:calcit
yarn test:js
yarn test:wasm
```

运行默认示例可使用 `calcit calcit.cirru`；JS 示例使用 `calcit calcit.cirru js` 后执行 `node main.mjs`。
`yarn test:wasm` 包含原编译和运行断言，不需要另起重复编译步骤。

## 类型门禁与 WASM 范围

保留完整 strict、两个入口的动态方法检查，以及原未解决类型、覆盖缺口、nil、弃用调用和 unsafe 的零债务政策，不生成基线或放宽限制。
具体命令见 [docs/quality-gate.md](docs/quality-gate.md)，与 CI 保持一致；弱类型报告用于定位债务，不能替代严格检查和运行测试。

原生与 JS 执行完整 test 入口，WASM 只对原 18 个显式导出的探针验证，不承诺每个工具函数都支持 WASM。
代码生成仍可能将未调用的不支持依赖生成 trapping stub，不将这些提示隐藏或当作完整后端支持。
WASM 必须使用带该功能的完整 CLI；官方 Linux 标准资产包含 WASM，no-wasm 资产不能用于本项目原测试。
自行构建时可使用 `cargo install calcit --version 0.74.4 --features wasm --locked`，不删除 WASM 测试绕过缺失功能。

CI 仅运行原测试，没有部署步骤。Actions 使用精确正式 tag，npm 年龄门禁为一小时，无单包例外。
工作流参考 <https://github.com/calcit-lang/calcit-workflow>。

## License

MIT
