# bsync

Standalone, publishable Blood folder auto-sync package for syncing directories across machines (for example over Tailscale / WireGuard), with zero-lock flat-file JSON/JSONL state and content-addressed BLAKE3 blob storage, pure-Blood 3-way text merge, lossless conflict preservation, mass-delete protection, and a pluggable `SyncCipher` seam for end-to-end encryption.

## Features

- **Zero application lock-in**: `bsync` has no dependency on Fieldnotes or any UI framework.
- **Pure-Blood 3-way text merge**: Disjoint line edits merge cleanly without conflict markers; overlapping edits and binary/JSON collisions never lose data and preserve the local version in a deterministic conflict copy (`dir/note.conflict-<device>-<stamp>.md`).
- **Compare-and-swap (CAS) revisions**: Optimistic `expected_rev` commits return `409 Conflict` with the server's latest revision so clients pull, merge, and converge automatically.
- **Safety guards**: Path traversal/control-char/Windows-drive rejection, built-in & custom ignore rules, atomic temp-file + rename writes, case-only rename support, cursor resync on pruned history, and mass-delete protection.
- **Zero-SQLite flat-file + content-addressed blob storage**:
  - **Client (`<folder>/.bsync/`)**: `state.json` (written atomically via `.tmp` + rename) stores only compact file metadata and `base_hash` pointers, while common-ancestor snapshots live under `bases/<hash_hex>` and are read lazily only when a 3-way merge runs. `read_status()` reads only `state.json` with zero locks and zero blob I/O.
  - **Server (`<data_dir>/`)**: Content-addressed blobs live at `blobs/<first2hex>/<hash_hex>` (deduplicated, idempotent O(1) writes); each vault stores `vaults/<vault_id>/meta.json` and append-only `vaults/<vault_id>/revisions.jsonl` with strict `vault_id` and hex-hash path validation.
- **Live watcher daemon (`watch`)**: Recursive filesystem watching with burst debouncing plus periodic fallback polling.
- **Deterministic testing & formal verification**: `MemTransport` + `std.sys.MemFs` multi-device convergence tests plus exhaustive finite-state model checking via `pkg/verify`.

## Adding `bsync` as a Blood Package

Add via Git tag:

```sh
blood pkg add github:portavion/bsync@v0.2.0 \
  --caps Clock,Env,Fs,Net,Process,Random,Scheduler,Stdio \
  --allow-ffi
```

Or in your `package.blood`:

```blood
Package {
    name: "my-app"
    version: "0.1.0"
    deps: [
        Dep {
            name: "bsync"
            source: .Git { url: "https://github.com/portavion/bsync.git", tag: "v0.2.0" }
            caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
            allow_ffi: true
        }
    ]
}
```

Library entrypoints include:
- `bsync.load_config(path)` / `bsync.save_config(path, cfg)`
- `bsync.sync_once(cfg)` / `bsync.sync_once_http(cfg)`
- `bsync.read_status(cfg) -> bsync.SyncStatus`
- `bsync.run_daemon(cfg, max_cycles)`
- `bsync.serve(bind, data_dir, bearer_token)`
- `bsync.run_cli(args)`

## CLI Usage

Build the standalone binary:

```sh
blood build bsync.main -o bsync
```

### 1. Start the sync server (e.g., on a Tailscale node)

```sh
./bsync serve --bind 100.64.0.10:8787 --data-dir /var/lib/bsync --token-file /etc/bsync.token
```

Or bind on all interfaces:

```sh
./bsync serve --bind 0.0.0.0:8787 --data-dir ./bsync-data --token my-secret-token
```

### 2. Initialize each client machine

```sh
./bsync init \
  --folder ~/Notes \
  --server http://100.64.0.10:8787 \
  --vault personal \
  --device laptop \
  --token my-secret-token
```

This writes `~/Notes/.bsync/config.json`.

### 3. Run one-shot sync, check status, or run the live daemon

```sh
./bsync once --folder ~/Notes
./bsync status --folder ~/Notes
./bsync daemon --folder ~/Notes
```

## HTTP v1 Protocol

All `/v1/vaults/*` endpoints accept `Authorization: Bearer <token>` when the server is configured with a token:

- `GET /v1/health` — liveness probe (`{"status":"ok","version":"0.2.0"}`)
- `GET /v1/vaults/{vault_id}/info` — `VaultInfo` (`latest_seq`, `pruned_before_seq`)
- `GET /v1/vaults/{vault_id}/changes?since=<seq>&limit=<n>` — `ChangesResponse`
- `GET /v1/vaults/{vault_id}/snapshot` — `SnapshotResponse` (latest live revision of each file)
- `POST /v1/vaults/{vault_id}/revisions` — CAS commit (`200 CommitResponse` or `409 ConflictResponse`)
- `GET /v1/vaults/{vault_id}/blobs/{hash}` — raw blob download (`application/octet-stream`)
- `PUT /v1/vaults/{vault_id}/blobs/{hash}` — content-addressed blob upload

## Upgrading to End-to-End Encryption (`SyncCipher`)

By default, `bsync` uses `PlaintextCipher`, which relies on transport-level encryption such as Tailscale / WireGuard and avoids unaudited cryptographic primitives.

Every blob uploaded to or downloaded from `SyncTransport` passes through the `SyncCipher` service:

```blood
pub shareable service SyncCipher default PlaintextCipher {
    fn seal(data: [u8]) -> Vec<u8> fails { SyncError };
    fn open(data: [u8]) -> Vec<u8> fails { SyncError };
}
```

To add end-to-end encryption without modifying any sync engine code, implement a `layer` over an audited AEAD library (for example, an FFI binding to `libsodium`'s `crypto_aead_xchacha20poly1305_ietf` or a future audited `std.crypto` AEAD) and provide it around `bsync.sync_once` or `bsync.run_daemon`:

```blood
pub layer SodiumCipher(key: [u8; 32]): bsync.SyncCipher {
    fn seal(data: [u8]) -> Vec<u8> fails { bsync.SyncError } {
        // Generate 24-byte random nonce, encrypt + authenticate with XChaCha20-Poly1305,
        // return nonce || ciphertext || tag.
        ...
    }

    fn open(data: [u8]) -> Vec<u8> fails { bsync.SyncError } {
        // Split nonce and ciphertext+tag, authenticate and decrypt,
        // fail bsync.SyncError.Cipher on tag mismatch.
        ...
    }
}

// Wire at the application root:
provide { SodiumCipher(vault_key), ... } {
    bsync.sync_once(cfg)?
}
```

## Verification

```sh
blood check bsync/
blood test bsync/
blood lint bsync/
```
