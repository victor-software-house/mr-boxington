# Changelog

## mbx [1.32.1-vsh.1](https://github.com/victor-software-house/mr-boxington/compare/v1.32.0...v1.32.1-vsh.1) - 2026-12-09

- The S3 remote cache stores each blob as one zstd frame under key layout `v2`, about a quarter of its raw size, and sends a `HEAD` before each create-only write so it skips objects the bucket already holds.
  Upstream mbx releases read only layout `v1`, so they do not see these objects.

