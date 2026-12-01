# ranga-nets

NNUE weights for [ranga](https://github.com/nchandur/ranga), my UCI chess engine.

## What's here

This repo holds no source code. Each network is published as a [release](../../releases), and the net file is attached to it as an asset. Releases are named after the engine version they ship with. 

## Usage

Ranga's `make build` fetches the net pinned in `internal/evaluate/nnue/weights/NET`, checks its SHA-256 checksum, and embeds it in the binary. The pinned URL and hash point at a release here, so a published release must never be edited or replaced.

To use a net from here with a local checkout of Ranga:

```bash
make EVALFILE=/path/to/ranga_125.bin
```

> Note: The architecture has to match the engine's `HiddenSize` and bucket counts, or it fails to load at startup.
