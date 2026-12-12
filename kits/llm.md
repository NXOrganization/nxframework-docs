# LLM

Your product's language model runs **in its own containers, on every target** — this machine, a
cloud VM, your own Linux box. While your product uses this self-hosted model, nothing is sent to an
outside AI service.

```
ai: general        (or legal, or medical)
```

## The three containers

| Container | What it does | What it may reach |
|---|---|---|
| download (`product-llm-pull`) | fetches the model's weights once, at install, and checks every file | the internet — the only one that may |
| model (`product-llm-backend`) | runs the model (llama.cpp or vLLM) | nothing outside: an internal network only |
| gateway (`product-llm`) | the one door: checks the app's key, limits requests, keeps the model's reasoning apart, never passes on internal errors, logs no content | the app and the model only |

## Choosing the model

The profile (`general`, `legal`, `medical`) and the host's **GPU memory** pick the default:

| Host | general / legal | medical |
|---|---|---|
| no GPU (this machine, the default 2-CPU servers) | Qwen3 4B — **for development only** | MedGemma 4B, else Qwen3 4B |
| one 24–32 GB GPU | Qwen3 32B (4-bit) | MedGemma 27B, else Baichuan-M2 32B |
| one 40–48 GB GPU | Qwen3 32B | MedGemma 27B |
| one 80 GB GPU, or more | gpt-oss-120b | gpt-oss-120b |

**Legal and medical work needs a GPU host** (a cloud GPU instance or a box with an NVIDIA card).

## A GPU host

- **`/target`** asks each environment's GPU tier (none, 24, 48 or 80 GB), suggests the
  provider's instance (for example AWS `g6.xlarge`, Google Cloud `g2-standard-8`, a DigitalOcean
  GPU Droplet) and an image that already has the NVIDIA driver, and lists the steps in your
  `TO_DO.md` — including asking the provider for GPU quota, which usually starts at zero. You
  create the VM; `/target` never does.
- **`/install`** checks the GPU driver, installs NVIDIA's container toolkit if it is missing, and
  starts the model **after** the rest of the product. If anything about the GPU or the model is
  wrong, you get a warning and the product runs without AI — the product itself never goes down
  because of the LLM.

A model is used only once it is **pinned**: in the product's `llm/catalog.json`, its `revision` is
set to an exact version of the published model, and its licence is accepted where needed (MedGemma
uses Google's Health AI terms and needs a Hugging Face token). Models named only in secondary
sources are marked "verify" and never chosen until checked; a model with a non-commercial licence
(Cohere Command A) is excluded.

## Settings (`Installer/secrets.env`)

| Key | Meaning |
|---|---|
| `PRODUCT_LLM=on` | run the LLM |
| `PRODUCT_LLM_MODEL` | the model's id in the catalog |
| `PRODUCT_LLM_BACKEND_IMAGE` | the llama.cpp server or vLLM image, pinned |
| `PRODUCT_LLM_GPU=nvidia` | use the GPU (empty: CPU) |
| `PRODUCT_LLM_HF_TOKEN` | only for a gated model; used by the download only |

The key the app uses to reach the gateway is made by the install and kept.

## Checking it

After `/install`, the gateway's health shows `ready: true`; the app's AI features answer; a call
without the key is refused.
