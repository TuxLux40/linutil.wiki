# Ollama + ROCm on AMD (RX 7600, gfx1102, 8 GB VRAM)

This guide explains how Ollama uses your AMD GPU via ROCm on Linux, what the logs mean, why it sometimes falls back to CPU, and how to test and pick models that fit your VRAM.

## Key Concepts

- **Ollama**: Runtime and model manager for local LLMs. It runs a background server ("ollama serve") and exposes a simple CLI/API.
- **ROCm**: AMD’s GPU compute stack (driver, runtimes, libraries). Ollama uses ROCm to accelerate models on AMD GPUs.
- **llama.cpp / GGML**: A family of CPU/GPU-optimized LLM kernels and tensor formats used by Ollama under the hood. GGML backends include CPU and GPU variants (CUDA/ROCm/Vulkan).
- **GFX IP (e.g., "gfx1102")**: AMD GPU architecture identifier. "gfx1102" corresponds to RDNA3 Navi33 (e.g., RX 7600 8 GB). Some GFX variants are “unofficial” in a given ROCm build and may need an override.
- **Quantization (e.g., "Q4_K_M")**: Reduces model weight precision to shrink memory usage with minimal accuracy loss. Lower numbers (Q3/Q4) use less memory; higher (Q5/Q6) are more accurate and heavier.

## Why GPU Acceleration Sometimes Fails

- **Unsupported or partially supported GFX**: If the exact GFX IP isn’t enabled in your ROCm build, GPU discovery can crash or be skipped. An environment override often fixes this.
- **Driver/library mismatch**: Mixing Mesa/AMDGPU/ROCm versions can cause "rocBLAS" aborts or "libggml-hip.so" crashes during discovery.
- **Low VRAM**: If a model (plus KV cache) doesn’t fit, Ollama may operate in “low VRAM mode”, offloading fewer layers or falling back to CPU.
- **Missing ROCm pieces**: Tools like "rocminfo" aren’t required to run, but help diagnose visibility and GFX IP.

Typical benign symptom: a one-time “runner crashed” during GPU discovery, followed by a successful run that clearly uses ROCm. If the logs show layers offloaded to GPU afterward, you’re fine.

## How To Check If GPU Is Used

- Quick manual test:

  1. Run a tiny model:
     ```bash
     ollama run qwen3:0.6b "Say: GPU test"
     ```
  2. Inspect logs for ROCm usage:
     ```bash
     journalctl -u ollama.service -n 100 --no-pager -l
     ```
  3. You should see lines like:
     - "ggml_cuda_init: found 1 ROCm devices ... gfx1102"
     - "load_backend: loaded ROCm backend ... libggml-hip.so"
     - "inference compute ... library=ROCm compute=gfx1102"
     - "offloaded 29/29 layers to GPU" (numbers vary per model)

- Automated test script: see [scripts/hardware/ollama-gpu-test.sh](../scripts/hardware/ollama-gpu-test.sh).

## Recommended Models for 8 GB VRAM (RX 7600 / "gfx1102")

- Prefer small models (0.5B–4B) with quantization like "Q4_K_M" for stable GPU offload:
  - Qwen3 0.6B ("qwen3:0.6b") — tiny, fast, good sanity test.
  - Qwen3 4B ("qwen3:4b") — capable general model; fits with Q4 on 8 GB.
  - Gemma 3 4B ("gemma3:4b") — similar footprint to Qwen3 4B.
  - TinyLlama 1.1B ("tinyllama:1.1b") — very small baseline.
- 7B and larger models will usually be too tight for full GPU offload on 8 GB, unless very aggressively quantized and with reduced context.

Tips:

- Use quantizations like "Q4_K_M" (balanced), try "Q5_K_M" if headroom allows. Heavier quantization reduces VRAM but may degrade quality.
- Keep context windows modest (e.g., 2–4K) to keep KV cache small.

## Suggested ROCm Overrides (Only If Needed)

If you see repeated discovery crashes or CPU-only runs, set these for the "ollama" service:

```bash
sudo systemctl edit ollama.service
# [Service]
# Use your GFX IP → gfx1102 ≈ 11.0.2
Environment="HSA_OVERRIDE_GFX_VERSION=11.0.2"
# Optional: can improve stability on some setups
Environment="HSA_ENABLE_SDMA=0"

sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Notes:

- Your GPU reports as "gfx1102" (RDNA3). The override translates to "11.0.2".
- Install tools if missing:
  ```bash
  sudo pacman -S ollama ollama-rocm rocm-hip-sdk rocminfo
  rocminfo | grep -E 'Name:|gfx[0-9]+'
  ```

## Troubleshooting Checklist

- Logs show ROCm device and "loaded ROCm backend"? If yes, you’re accelerated.
- Seeing "runner crashed" once but then successful offload? Usually harmless.
- Persistent CPU-only? Try the override above, ensure packages are up to date, and reboot.
- Still stuck? Capture `journalctl -u ollama.service -b --no-pager -l` and share.

## Quick Commands

```bash
# List models
ollama list

# Run a quick GPU test
ollama run qwen3:0.6b "Say: GPU test"

# Inspect last logs for GPU offload
journalctl -u ollama.service -n 100 --no-pager -l

# Automated test (see script below)
bash scripts/hardware/ollama-gpu-test.sh
```

---

This setup was validated on an AMD Radeon (8 GB, "gfx1102"), where logs show `inference compute ... library=ROCm compute=gfx1102` and `offloaded ... layers to GPU`.
