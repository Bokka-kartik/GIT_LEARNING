# Local model files and inference

## If I've downloaded a model from Hugging Face, why can't I just run it?

The model weights are data; an inference runtime is the program that loads them, performs computation, and produces a result. Hugging Face can host model weights, tokenizers, configuration and example code together, but downloading one file does not install a compatible runtime.

Ollama automates much of the model packaging and serving workflow. I want to learn the lower-level pieces so I can make deliberate model and inference choices instead of depending on that convenience layer.

| Piece | What I can learn |
| --- | --- |
| Model card and license | What task the model supports, provenance, limitations and allowed use |
| Weights | Learned parameters, commonly stored in Safetensors or GGUF for compatible language models |
| Architecture and configuration | How the runtime interprets the weights; dimensions, layers and supported context |
| Tokenizer | How text becomes token IDs (for text-based models); it must match the model |
| Runtime | The inference engine, device selection, memory allocation and output generation |

Safetensors is a tensor storage format, not a runtime or an instruction to change weights. GGUF is a container format used by llama.cpp-compatible models. Having access to model weights is different from knowing how to train or modify them. Avoid editing model weights or architecture settings arbitrarily: a mismatched shape, tokenizer or architecture can prevent correct inference.

I can start with the original pretrained files, change supported inference parameters (context, sampling, threads, CPU/GPU offload), and measure latency and memory. Fine-tuning, distillation, new quantization and training are separate experiments. Even an open-weight model may have license or training-data limits; inspect the model card rather than assume every download is fully open source.

[llama.cpp](https://github.com/ggml-org/llama.cpp) is useful for supported GGUF language models; [Hugging Face Transformers](https://huggingface.co/docs/transformers/index) is another route for supported pretrained architectures. Neither is a universal format loader. Choose the runtime after checking the architecture and format, not before.

## Why did a 38 MB speech model turn into a much larger repository?

On December 31, 2026, I explored [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR), an on-device speech-to-text model family. The model card reported roughly 30–38 MiB compressed per language pack (38 packs supporting approximately 75 languages and script variants), around 100 MiB working memory. The entire Hugging Face repository was about 11.4 GB because it also included float32 checkpoints and training material. The runtime models folder was about 1.36 GB.

The ready-to-use INT4 pack `ta-te-kn-ml.tzf.gz` is about 38.7 MB and supports Tamil, Telugu, Kannada and Malayalam. A different pack is needed for other languages; no single small file supports all languages. Download only the desired pack from the [model files](https://huggingface.co/TelegramMessenger/TinyASR/tree/main/models). I downloaded a pack, but did not run the model yet.

The format is specific to TinyASR, so it is not a GGUF model for llama.cpp and must not be assumed to run through Ollama or Transformers. The [official TinyASR runtime](https://github.com/dkaraush/tinyasr) is a Rust library with a C API, rather than a standalone executable. Building the native library requires a suitable Rust toolchain. Cargo was not available in my current Windows setup.

## Can I try inference without installing Rust?

The upstream project provides a [WebAssembly demo](https://dkaraush.github.io/tinyasr/web/) and a [prebuilt WASM runtime](https://github.com/dkaraush/tinyasr/blob/main/web/tinyasr.wasm). The web source loads its assets from a model directory and decompresses the gzip pack before inference. That gives me a candidate local route: obtain matching official demo/runtime and supporting assets, put the selected language pack in the expected models directory, serve the files locally over loopback HTTP and test a harmless audio recording.

This would run inference in the browser without compiling Rust. It still needs a first-time download of the runtime, speech-activity model and other required assets. I should verify that no audio leaves the machine and that a clean offline session can load the local files before I claim offline operation. No Rust installation, local test server or successful transcription has been verified yet.

My next step is one small offline inference test with the downloaded pack, then compare a compatible language model under llama.cpp with the same model in Ollama. Record actual memory, latency and output quality. Keep original weights and configuration unchanged until the model-loading and inference flow is understood.
