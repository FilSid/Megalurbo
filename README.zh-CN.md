# Megalurbo

Megalurbo 为 AI 辅助的 Lean 4 形式化提供增量诊断、常驻的 Lean 环境和多任务调度。

[English](README.md) · [命令指南（英文）](docs/commands.md) · [参与开发](CONTRIBUTING.md)

你可以查看一条策略执行前后的目标，修改证明后定位首条错误，再启动新的 Lean 进程严格检查已保存的文件。
Megalurbo 在本机调用官方 Lean 编译器和 Beam 服务，无需模型或 API 密钥。

## 试一份证明

当前版本面向 **Apple Silicon 上的 macOS**。需要 Rust 1.89+ 和 Cargo、可通过
`python3` 调用的 Python 3.11+，以及通过 Elan 安装的官方 `leanprover/lean4:v4.36.0`
工具链。Rust 可执行文件内嵌的 Python 适配器只依赖标准库。
[示例证明](examples/Proof.lean)只导入 Lean 自带的 `Std`。

如果还没有指定的 Lean 版本，先执行 `elan toolchain install leanprover/lean4:v4.36.0`。
然后在仓库根目录打开终端，执行以下命令。

```sh
cargo build --release --locked --offline
export MEGA="$PWD/target/release/megalurbo"
export MEGALURBO_HOME="$PWD/.lab/demo-state"
cd examples
unset LEAN_PATH LEAN_SRC_PATH
"$MEGA" check Proof.lean
"$MEGA" serve &
```

本例中 `check` 成功时没有输出。等到出现 `ready`，在同一个终端执行下面两条命令。

```sh
"$MEGA" goal Proof.lean:4:3
"$MEGA" hover Proof.lean:4:14
```

第一条返回的 JSON 中，`before` 显示执行 `exact` 前的目标 `n ≤ n + m`，`after`
是空列表。第二条显示 `Nat.le_add_right` 的类型。行列从 1 开始，列按 Unicode 码点计数。

试着把 `Proof.lean` 最后两个参数 `n m` 对调成 `m n`，保存后执行
`"$MEGA" errors Proof.lean`。你会看到 `status` 变为 `errors`，并收到声明
`leSum` 中的类型不匹配提示。恢复原来的顺序并保存，再执行下列命令结束会话。

```sh
"$MEGA" verify Proof.lean
"$MEGA" identity Proof.lean
"$MEGA" stop
```

**怎样判断检查结果？** 预览命令正常退出时，Lean 仍可能报告错误，请读 `status` 和
`counts`。本例中，`verify` 应当正常退出，且 `strict_exit` 为 0。`identity`
会返回本次会话中当前版本最近一次严格检查的退出码，没有对应记录时为 `null`。

## 在自己的项目中使用

使用工具链版本一致、可信且独立的工作副本。先准备依赖并编译所需的导入模块。
保持 `MEGA` 指向可执行文件的绝对路径，再从项目根目录获取搜索路径并启动前台会话。

```sh
unset LEAN_PATH LEAN_SRC_PATH MEGALURBO_HOME
export LEAN_PATH="$(lake --no-cache env printenv LEAN_PATH)"
"$MEGA" serve
```

在另一个终端运行客户端命令，保持项目根目录、工具链、搜索路径和私有状态目录一致。
重新构建或更新依赖前用 `"$MEGA" stop` 停止会话。
Lean 代码、Lake 配置和插件都可以使用你的权限执行操作。

| 任务 | 命令 |
| --- | --- |
| 检查已保存的草稿 | `errors FILE`、`preview FILE`、`goal FILE:LINE:COLUMN`、`hover FILE:LINE:COLUMN` |
| 查看声明 | `type MODULE NAME` |
| 严格检查 | 会话内用 `verify FILE`，单独检查用 `check FILE` |
| 连续提交编辑 | `watch [DOCS]`、`scratch DIR`、`pool DOCS` |
| 调度作业 | `slots N`、`build [--mixed] TARGET...`、`audit FILE [ARGS...]` |

[命令指南](docs/commands.md)介绍了会话限制、共享队列、如何配合 Megaloogle 查询，以及构建中断后的恢复方法。
验收时仍需完成项目的完整构建、公理检查和数学审查。

[MIT 许可证](LICENSE) · [引用信息](CITATION.cff)
