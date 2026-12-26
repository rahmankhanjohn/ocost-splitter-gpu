# ocost-splitter-gpu

[![Go Version](https://img.shields.io/github/go-mod/go-version/rahmankhanjohn/ocost-splitter-gpu)](https://github.com/rahmankhanjohn/ocost-splitter-gpu)
[![License](https://img.shields.io/github/license/rahmankhanjohn/ocost-splitter-gpu)](LICENSE)
[![Release](https://img.shields.io/github/v/release/rahmankhanjohn/ocost-splitter-gpu)](https://github.com/rahmankhanjohn/ocost-splitter-gpu/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/rahmankhanjohn/ocost-splitter-gpu/ci.yml)](https://github.com/rahmankhanjohn/ocost-splitter-gpu/actions)

An [OpenCost](https://www.opencost.io/) custom cost plugin that splits shared/unattributed **GPU pool costs** across namespaces based on GPU utilization, with health checks and auto-reconnection.

## Why this exists

OpenCost provides granular Kubernetes cost allocation, but shared GPU pool costs (unattributed GPU capacity) often remain unallocated. This plugin reads the shared/unattributed GPU pool from the OpenCost allocation API and splits it proportionally across the namespaces that consumed GPU resources, giving you accurate per-namespace GPU cost visibility.

## How it works

1. **Parse** — Fetches CustomCostResponse from the OpenCost allocation API and extracts GPU-specific allocations (GPU cost, count, model, memory, utilization)
2. **Split** — Distributes the shared GPU pool across target namespaces proportionally based on their existing GPU cost, using a configurable split ratio
3. **Emit** — Returns FOCUS-compatible CustomCost rows that OpenCost can ingest as attributed GPU costs
4. **Health check** — Periodically validates config (split ratio must be 0–1) and marks itself healthy/unhealthy
5. **Auto-reconnect** — On split failure, attempts reconnection with exponential backoff before retrying

## Configuration

Create a JSON config file (path provided via OpenCost plugin config):

```json
{
  "split_ratio": 0.5,
  "pool_cost_key": "shared_gpu_pool",
  "target_cost_key": "attributed_gpu_cost",
  "log_level": "info"
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `split_ratio` | float64 | 0.5 | Fraction of the pool to split (0.0–1.0) |
| `pool_cost_key` | string | — | Label key identifying shared GPU pool costs |
| `target_cost_key` | string | — | Label key for attributed GPU costs |
| `log_level` | string | `"info"` | Logging level (debug, info, warn, error) |

## Build

```bash
git clone https://github.com/rahmankhanjohn/ocost-splitter-gpu.git
cd ocost-splitter-gpu
go mod tidy
go build -o ocost-splitter-gpu ./cmd/main/
```

## Test

```bash
go test ./...
```

## Install as OpenCost Plugin

Deploy as a sidecar container alongside OpenCost, configured as a `CustomCostSource` plugin. See the OpenCost plugin documentation for deployment details.

## Development

- Write tests for all new functionality (allocation parsing, row building, split logic, health checks)
- Run `go vet ./...` and `gofmt -l .` before committing
- All commits must include DCO sign-off (`Signed-off-by`)

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

## Roadmap

- [x] GPU cost parsing from OpenCost CustomCostResponse
- [x] Proportional pool cost splitting
- [x] Health checks with auto-reconnection
- [x] FOCUS-compatible output rows
- [ ] Per-GPU-model cost tracking (A100, H100, T4, etc.)
- [ ] Multi-cluster cost aggregation
- [ ] Web UI for cost visualization

## License

Apache License 2.0

## Security

If you discover a security vulnerability, please report it responsibly by opening an issue or emailing security@rahmankhanjohn.com.
