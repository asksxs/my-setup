# my-setup

Personal setup configs, hosted helper assets, and 1-click Google Colab inference notebooks.

## Qwen4-35B-A3B Abliterated (`SC117`) — Auto-Scaling Colab PolyStrata Server

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/asksxs/my-setup/blob/main/colab/Qwen4_PolyStrata_Colab.ipynb)

Zero-compile, zero Google Drive sign-in setup powered by PolyStrata `v0.2.20-poly.15`, DFlash2 speculative decoding, optional GPU/CPU elastic vision (`mmproj-BF16.gguf`), a live VM Uptime & Est. CCU timer, and a 45-minute idle auto-unassign kill switch.

### Quick Launch
1. Click the **Open In Colab** badge above.
2. **Runtime -> Change runtime type** -> pick **L4**, **A100**, **G4**, or **T4 + High-RAM** -> **Save**.
3. Leave `GPU_PROFILE = "AUTO"`, `MODEL_QUANT = "AUTO"`, and `KV_MODE = "AUTO"` and run **Cells 1 -> 3** (no Google Drive login popup needed by default).

### Auto-Selected Quant & KV Matrix

| Colab GPU | VRAM | Auto Quant | Auto KV Mode | Measured / Target Speed |
|---|---|---|---|---|
| **T4 High-RAM** | 15 GB | `SC117 IQ3_XXS` | `BASINKV` (`reserve 512`, `tail-skip 4`) | `51–55 tok/s` up to `256K` |
| **L4** | 22.5 GB | `SC117 IQ3_XXS` | `BASINKV` (`reserve 256`) | `~95 tok/s` up to `384K` (`100%` VRAM) |
| **A100 40 GB** | 40 GB | `SC117 UD-Q6_K_XL` | `BASINKV` (`reserve 256`) | `~95–148 tok/s` (`100%` VRAM) |
| **A100 80 GB / G4 96 GB** | 80–96 GB | `SC117 UD-Q8_K_XL` | **`Q8_0_LOSSLESS` (`--kv q8_0`)** | Up to `~200–305 tok/s` |

## Hosted Assets
- [`colab/Qwen4_PolyStrata_Colab.ipynb`](colab/Qwen4_PolyStrata_Colab.ipynb) — Main auto-scaling Qwen4 PolyStrata Colab notebook
- [`colab/qwen4-expert-profile.txt`](colab/qwen4-expert-profile.txt) — Qwen4-35B-A3B routed expert popularity table (`114 KB`)
