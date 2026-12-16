---
title: 运行本地 DevNode
description: 在本机构建并运行原生 JamScript 服务，自动安装执行器并持久化状态。
---

# 运行本地 DevNode

用 `jams dev` 在本机测试单个原生 JamScript 服务。DevNode 通过 Jambda 执行
编译后服务的 Refine 和 Accumulate 入口，将应用状态、待执行交易和回执存入
SQLite，并在回环地址提供 HTTP API。

## 1. 准备工具链

预编译执行器支持 **Linux x86-64，glibc 2.34 或更新版本**。
请准备 Git、curl、支持虚拟环境的 Python 3.11 或更新版本，以及通过 rustup
安装的 Rust。此流程使用 JamScript 源码版。

```bash
git clone https://github.com/ArcheLabs/JamScript.git
cd JamScript
rustup toolchain install nightly-2026-05-02 --component rust-src
cargo install cargo-jam-build --version 0.2.0 --locked

python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r tools/jam-native/requirements.txt

cargo build --locked -p jamscript-cli
export PATH="$PWD/target/debug:$PATH"
```

仓库已固定 Rust 工具链。本流程在 JamScript 主分支提交
[`8be8a08`](https://github.com/ArcheLabs/JamScript/commit/8be8a0840172e0420cd882e6755921a81f2f5e6c)
上核对。如需使用发行版托管编译器和网络 Backend，请参阅[安装 JamScript](./installation.md)。

## 2. 构建计数器并启动节点

从 JamScript 源码目录运行以下命令。首次启动请使用新的数据目录。

```bash
jams native build examples/jam-native-counter/service.ts --output .jams/dev/counter
jams dev --artifact .jams/dev/counter --data .jams/dev/db --service 1000
```

本机没有执行器时，`jams dev` 会下载
[锁定的 DevNode 执行器](https://github.com/ArcheLabs/JamScript/releases/tag/devnode-probe-0.1.0)。
它使用源码中固定的 SHA-256 校验压缩包与二进制，再将执行器缓存到
`$XDG_CACHE_HOME/jamscript/engines`，默认路径为 `~/.cache/jamscript/engines`。
自动安装无需私有 Jambda 源码访问权限。后续启动可离线复用已验证的缓存。

也可以用 `--engine /绝对路径/probe` 显式指定执行器。显式指定的路径优先，其次使用
本机已构建的执行器，最后尝试下载。

## 3. 提交并读取交易

保持节点运行。在第二个终端检查服务健康状态、提交加法交易、等待回执，然后读取计数。

```bash
base=http://127.0.0.1:8787/v1
curl -fsS "$base/health"
tx=$(curl -fsS "$base/transactions" \
  --json '{"requestId":"docs-counter-1","action":"increment","args":{"delta":3}}' |
  python3 -c 'import json, sys; print(json.load(sys.stdin)["id"])')
curl -fsSN "$base/transactions/$tx/events"
curl -fsS "$base/query" --json '{"query":"count"}'
```

新计数器的交易进入 `committed` 后，查询会返回 `"value": "3"`。
回执中的 `confirmation` 为 `"local"`，`finalized` 为 `false`。
连接中断后，可用相同请求 ID 和参数重试以查回同一提交。再次执行加法时，
请使用新的请求 ID。

## 4. 重启并检查持久化

按 Ctrl+C 停止节点。在同一源码目录中使用原数据目录重启。

```bash
jams dev --data .jams/dev/db
```

查询仍会返回 `3`。数据库保存服务身份、代码、ABI、状态和回执。更换服务时请使用新的
数据目录。

## 开发范围

- DevNode 在本机运行单个服务。请只运行可信产物，并将原始 API 保持在回环地址。
- 对于签名交易，请检查本地回执的 `wroteState` 并读取交易后的业务状态。
  有效的调用可能消耗 nonce 而未改变应用状态。
- 验证网络最终性需要连接已配置的开发网络。发行版网络流程见[部署到 MiniJAM](./quickstart.md)。
- 更多用法见 [DevNode API 与恢复手册](https://github.com/ArcheLabs/JamScript/blob/main/tools/jambda-probe/DEVNODE.zh-CN.md)
  和 [Locus 应用源码](https://github.com/ArcheLabs/locus)。
