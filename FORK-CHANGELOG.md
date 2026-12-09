# Changelog

## mbx [2.6.1-vsh.1](https://github.com/victor-software-house/mr-boxington/compare/v2.2.1-vsh.1...v2.6.1-vsh.1) - 2026-12-29

- Rebased onto upstream mbx 2.6.1 (native `Content-Encoding: zstd` on canonical `v1/` layout, ~69% lower per-command overhead, binary local metadata caches, and upstream security/correctness fixes).
- Default S3 blob uploads to zstd compression at level 3 (`MBX_REMOTE_S3_COMPRESSION=zstd`, `MBX_REMOTE_S3_COMPRESSION_LEVEL=3`), overridable via config or environment.
- Probe S3 blobs and action results with `HEAD` before compressing or issuing conditional `PUT`s, avoiding Cloudflare R2 Class A `412` write charges and redundant zstd compression CPU/I/O.
- Raised S3 blob lifecycle renewal age from 1 hour to 24 hours to cut redundant renewal writes against multi-day bucket lifecycle rules.

## mbx [2.2.1-vsh.1](https://github.com/victor-software-house/mr-boxington/compare/v2.0.2-vsh.1...v2.2.1-vsh.1) - 2026-12-18

- Rebased onto upstream mbx 2.2.0.
- Integrated S3 `HEAD` existence checks with upstream's write stall budget and preserved the error chain on streaming zstd downloads so mid-stream disconnects retry cleanly.
- Forward `--edition` (defaulting to `2015` when absent) on `rustdoc --merge=finalize` so nightly rustdoc stops warning once per documented crate.
- Added native Windows x64 release (`mbx-x86_64-pc-windows-msvc.zip`) built with `MBX_REQUIRE_BUILD_SCRIPT_LAUNCHER=1`.

## mbx [2.0.2-vsh.1](https://github.com/victor-software-house/mr-boxington/compare/v2.0.1...v2.0.2-vsh.1) - 2026-12-10

- Rebased onto upstream mbx 2.0.1. The release now carries a Developer ID signed and notarized `mbx-aarch64-apple-darwin.tar.gz` and a signed `packslip.sigstore.json`, so `mise use packslip:victor-software-house/mr-boxington` installs the fork, its shell completions and its skill on macOS and Linux.

## mbx [1.32.1-vsh.1](https://github.com/victor-software-house/mr-boxington/compare/v1.32.0...v1.32.1-vsh.1) - 2026-12-09

- The S3 remote cache stores each blob as one zstd frame under key layout `v2`, about a quarter of its raw size, and sends a `HEAD` before each create-only write so it skips objects the bucket already holds.
  Upstream mbx releases read only layout `v1`, so they do not see these objects.

