---
title: Run a Local DevNode
description: Build and run a native JamScript service locally with automatic engine installation and persistent state.
---

# Run a Local DevNode

Use `jams dev` to run and test a single native JamScript service on your
machine. The DevNode runs the compiled service's Refine and Accumulate entry
points with Jambda. It stores application state, pending transactions, and
receipts in SQLite and serves an HTTP API on loopback.

## 1. Prepare the toolchain

The downloadable engine supports **Linux x86-64 with glibc 2.34 or newer**.
You need Git, curl, Python 3.11+ with virtual environment support, and Rust
installed through rustup. Use the JamScript source checkout for this workflow.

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

The repository pins the Rust toolchain. This workflow was verified on JamScript
main at [`8be8a08`](https://github.com/ArcheLabs/JamScript/commit/8be8a0840172e0420cd882e6755921a81f2f5e6c).
For the published managed compiler and network backend workflow, see
[Install JamScript](./installation.md).

## 2. Build the counter and start the node

Run these commands from the JamScript checkout. Use a fresh data directory
for the first run.

```bash
jams native build examples/jam-native-counter/service.ts --output .jams/dev/counter
jams dev --artifact .jams/dev/counter --data .jams/dev/db --service 1000
```

With no local engine, `jams dev` downloads the
[pinned DevNode probe](https://github.com/ArcheLabs/JamScript/releases/tag/devnode-probe-0.1.0).
It verifies the archive and executable against SHA-256 hashes pinned in the
source, then caches the executable under `$XDG_CACHE_HOME/jamscript/engines`
(default `~/.cache/jamscript/engines`). Automatic installation works without
access to the private Jambda source. Subsequent launches can reuse the verified
cache offline.

The engine can also be set explicitly with `--engine /absolute/path/to/probe`.
An explicit path takes precedence over a locally built probe and the download.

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

Stop the node with Ctrl+C. From the same checkout, restart it with the same
data directory.

```bash
jams dev --data .jams/dev/db
```

The counter query still returns `3`. The database keeps the service identity,
code, ABI, state, and receipts. Use a new data directory to install a different
service.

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
