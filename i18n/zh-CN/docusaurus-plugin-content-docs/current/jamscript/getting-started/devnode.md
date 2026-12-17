---
title: 运行本地 DevNode
description: 在本机构建并运行原生 JamScript 服务，自动安装执行器并持久化状态。
---

# 运行本地 DevNode

用 `jams dev` 在本机测试单个原生 JamScript 服务。DevNode 通过 Jambda 执行
编译后服务的 Refine 和 Accumulate 入口，将应用状态、待执行交易和回执存入
SQLite，并在回环地址提供 HTTP API。

## 1. 用官方安装器安装

[JamScript v0.1.0-rc.13](https://github.com/ArcheLabs/JamScript/releases/tag/v0.1.0-rc.13) 在 **Ubuntu 24.04 x86-64（glibc 2.39 或更高版本）** 上随 CLI
安装 DevNode 运行时和预编译计数器。以普通用户运行安装器。

```bash
curl -fsSL https://install.minijam.xyz/jamscript | bash
export PATH="$HOME/.local/bin:$PATH"
jams --version
```

## 2. 启动计数器

在一个新的工作目录中运行：

```bash
jams dev --demo
```

首次启动时，如果本机没有执行器，DevNode 会自动下载锁定的
[probe 0.1.0](https://github.com/ArcheLabs/JamScript/releases/tag/devnode-probe-0.1.0)，
校验压缩包和可执行文件的 SHA-256，再缓存到
`$XDG_CACHE_HOME/jamscript/engines`，默认位于 `~/.cache/jamscript/engines`。
此流程无需 Python、Rust、JamScript 源码或私有 Jambda 仓库权限。
如需固定 RC13，请参阅[安装指南](./installation.md)。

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

按 Ctrl+C 停止节点。在同一工作目录中使用原数据目录重启。

```bash
jams dev --data .jams/dev
```

查询仍会返回 `3`。数据库保存服务身份、代码、ABI、状态和回执。更换服务时请使用新的
数据目录。

## 可选：从源码构建

自定义原生服务或修改编译器时，可以在 Linux 上从 RC13 源码构建。
准备 Git、支持虚拟环境的 Python 3.11+ 和 rustup，再运行以下命令。

```bash
git clone https://github.com/ArcheLabs/JamScript.git
cd JamScript
git checkout v0.1.0-rc.13
rustup toolchain install nightly-2026-05-02 --component rust-src
cargo install cargo-jam-build --version 0.2.0 --locked

python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r tools/jam-native/requirements.txt

cargo build --locked -p jamscript-cli
export PATH="$PWD/target/debug:$PATH"
```

```bash
jams native build examples/jam-native-counter/service.ts --output .jams/dev/counter
jams dev --artifact .jams/dev/counter --data .jams/source-demo
```

已有原生产物时，也可以直接用已安装的 CLI 运行。首次启动请指定新的数据目录。

```bash
jams dev --artifact /path/to/artifact --data /path/to/new-devnode-data
```

## 开发范围

- DevNode 在本机运行单个服务。请只运行可信产物，并将原始 API 保持在回环地址。
- 对于签名交易，请检查本地回执的 `wroteState` 并读取交易后的业务状态。
  有效的调用可能消耗 nonce 而未改变应用状态。
- 验证网络最终性需要连接已配置的开发网络。发行版网络流程见[部署到 MiniJAM](./quickstart.md)。
- 更多用法见 [DevNode API 与恢复手册](https://github.com/ArcheLabs/JamScript/blob/main/tools/jambda-probe/DEVNODE.zh-CN.md)
  和 [Locus 应用源码](https://github.com/ArcheLabs/locus)。
