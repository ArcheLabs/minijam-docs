---
title: Run a Local DevNode
description: Build and run a native JamScript service locally with automatic engine installation and persistent state.
---

# Run a Local DevNode

Use `jams dev` to run and test a single native JamScript service on your
machine. The DevNode runs the compiled service's Refine and Accumulate entry
points with Jambda. It stores application state, pending transactions, and
receipts in SQLite and serves an HTTP API on loopback.

## 1. Install with the official installer

[JamScript v0.1.0-rc.13](https://github.com/ArcheLabs/JamScript/releases/tag/v0.1.0-rc.13) ships the DevNode runtime and a compiled counter with the CLI on
**Ubuntu 24.04 x86-64 (glibc 2.39 or newer)**. Run the installer as a regular user.

```bash
curl -fsSL https://install.minijam.xyz/jamscript | bash
export PATH="$HOME/.local/bin:$PATH"
jams --version
```

## 2. Start the counter

From a fresh working directory, run:

```bash
jams dev --demo
```

On first start, DevNode downloads the pinned
[probe 0.1.0](https://github.com/ArcheLabs/JamScript/releases/tag/devnode-probe-0.1.0)
when no local engine is available. It checks the SHA-256 of both the archive
and executable, then caches the probe under `$XDG_CACHE_HOME/jamscript/engines`
(default `~/.cache/jamscript/engines`). The packaged workflow needs no Python,
Rust, JamScript source checkout, or private Jambda repository access.
To pin RC13, see the [installation guide](./installation.md).

## 3. Submit and read a transaction

Leave the node running. In a second terminal, check health, submit an
increment, wait for the receipt, and read the resulting count.

```bash
base=http://127.0.0.1:8787/v1
curl -fsS "$base/health"
tx=$(curl -fsS "$base/transactions" \
  --json '{"requestId":"docs-counter-1","action":"increment","args":{"delta":3}}' |
  python3 -c 'import json, sys; print(json.load(sys.stdin)["id"])')
curl -fsSN "$base/transactions/$tx/events"
curl -fsS "$base/query" --json '{"query":"count"}'
```

A fresh counter returns `"value": "3"` once the transaction is
`committed`. The receipt has `confirmation: "local"` and
`finalized: false`. Use the same request ID and payload to check a submission
after a transport error. Use a new request ID for another intentional increment.

## 4. Restart and verify persistence

Stop the node with Ctrl+C. From the same working directory, restart it with the same
data directory.

```bash
jams dev --data .jams/dev
```

The counter query still returns `3`. The database keeps the service identity,
code, ABI, state, and receipts. Use a new data directory to install a different
service.

## Optional source build

Build from the RC13 checkout on Linux for custom native services or compiler
development. Set up Git, Python 3.11+ with virtual environment support, and
rustup, then run these commands.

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

You can also run an existing native artifact with the installed CLI. Use a fresh data directory for its first start.

```bash
jams dev --artifact /path/to/artifact --data /path/to/new-devnode-data
```

## Development scope

- DevNode serves a single local service. Use trusted artifacts and leave the
  raw DevNode API on loopback.
- For signed actions, check `wroteState` on the committed receipt and verify the
  resulting business state. A valid action can consume a nonce without
  changing application state.
- Use a configured development network to test network finality. See
  [Deploy to MiniJAM](./quickstart.md) for the published network workflow.
- See the [DevNode API and recovery guide](https://github.com/ArcheLabs/JamScript/blob/main/tools/jambda-probe/DEVNODE.md)
  and the [Locus application source](https://github.com/ArcheLabs/locus) for
  examples beyond the public counter.
