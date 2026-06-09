# NVIDIA Device Plugin Helm Chart

Baseline Helm chart for the [NVIDIA Kubernetes device plugin](https://github.com/NVIDIA/k8s-device-plugin). Schedules the plugin DaemonSet on GPU nodes and creates an optional **RuntimeClass** for the nvidia container runtime.

## Subcharts

| Subchart | Source | Values prefix | Description |
|----------|--------|---------------|-------------|
| **nvidia-device-plugin** | [NVIDIA k8s-device-plugin](https://nvidia.github.io/k8s-device-plugin) | `nvidia-device-plugin.*` | DaemonSet, nodeSelector, runtimeClassName. |

## Templates

| Template | Purpose |
|----------|---------|
| `RuntimeClass.yaml` | RuntimeClass named in `runtimeClass.name` (default `nvidia`) |

## Configuration

Set `runtimeClass.name` / `handler` and ensure `nvidia-device-plugin.runtimeClassName` matches. Adjust `nodeSelector` for your GPU node labels.

## Install

```bash
helm dependency update .
helm template release . -f values.yaml -n nvidia-device-plugin
```

The upstream subchart rejects the default namespace; always pass `-n` (or `--create-namespace` on install).

## Support this project

I build tools to get the best homelab experience I can from what's available and to grow as a programmer along the way. If you'd like to contribute, donations go toward homelab operating costs and subscriptions that keep this tooling maintained. Optional and appreciated.

[![Donate with PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/donate/?business=9RHVW92WMWQNL&no_recurring=0&item_name=Optional+donations+help+support+Expected+Behaviors%E2%80%99+open+source+work.+Thank+you.&currency_code=USD)
