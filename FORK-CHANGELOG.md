# Changelog

## mbx [2.0.2-vsh.1](https://github.com/victor-software-house/mr-boxington/compare/v2.0.1...v2.0.2-vsh.1) - 2026-12-10

- Rebased onto upstream mbx 2.0.1. The release now carries a Developer ID signed and notarized `mbx-aarch64-apple-darwin.tar.gz` and a signed `packslip.sigstore.json`, so `mise use packslip:victor-software-house/mr-boxington` installs the fork, its shell completions and its skill on macOS and Linux.

## mbx [1.32.1-vsh.1](https://github.com/victor-software-house/mr-boxington/compare/v1.32.0...v1.32.1-vsh.1) - 2026-12-09

- The S3 remote cache stores each blob as one zstd frame under key layout `v2`, about a quarter of its raw size, and sends a `HEAD` before each create-only write so it skips objects the bucket already holds.
  Upstream mbx releases read only layout `v1`, so they do not see these objects.

