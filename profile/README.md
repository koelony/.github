<p align="center">
  <a href="https://koelony.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="logo-lockup-inverse.svg" />
      <img src="logo-lockup.svg" height="88" alt="Koelony" />
    </picture>
  </a>
</p>

<p align="center">
  <b>Cantonese ASR (speech-to-text), TTS (text-to-speech) and embedding models for Hong Kong.</b><br />
  香港廣東話語音識別、文字轉語音同 embedding 模型，有開源發佈，亦有用喺我哋產品嘅模型。
</p>

<p align="center">
  <a href="https://koelony.com">koelony.com</a> ·
  <a href="https://koelony.com/munia/">Munia</a> ·
  <a href="https://koelony.com/cloud/">Koelony Cloud</a> ·
  <a href="https://demo.koelony.com">Live demo</a> ·
  <a href="https://github.com/koelony/qwen3-asr-cantonese-hk">Qwen3-ASR Cantonese</a> ·
  <a href="https://github.com/koelony/koel-tts-pica">Pica TTS</a> ·
  <a href="https://github.com/koelony/koel-embed-elanus">Elanus-1 embeddings</a> ·
  <a href="https://huggingface.co/koelony">Hugging Face</a> ·
  <a href="https://www.linkedin.com/company/koelony">LinkedIn</a> ·
  <a href="https://www.threads.com/@koelony_hk">Threads</a>
</p>

---

**Koel + colony.** Every spring the Asian koel's rising _ko-el_ call is the sound of a Hong Kong
morning. We are a small colony of builders in Hong Kong, making speech and language models that
actually understand how Hong Kong speaks: colloquial characters (係, 喺, 嘅, 咗, 㗎) and
Cantonese–English code-switching included.

### Released

| Model                                  | What                                                                                          | Links                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Qwen3-ASR 1.7B Cantonese HK** (v2.1) | Most accurate. FLEURS CER 3.89% (Whisper large-v3: 20.97%), hotword biasing with 0% parroting | [GitHub](https://github.com/koelony/qwen3-asr-cantonese-hk) · [BF16](https://huggingface.co/koelony/Qwen3-ASR-1.7B-Cantonese-HK) · [GGUF](https://huggingface.co/koelony/Qwen3-ASR-1.7B-Cantonese-HK-GGUF) · [FP8](https://huggingface.co/koelony/Qwen3-ASR-1.7B-Cantonese-HK-FP8) · [NVFP4](https://huggingface.co/koelony/Qwen3-ASR-1.7B-Cantonese-HK-NVFP4)                                                                                                                                                                                                                   |
| **Qwen3-ASR 0.6B Cantonese HK**        | A third of the size, runs [in your browser](https://demo.koelony.com) on WebGPU               | [BF16](https://huggingface.co/koelony/Qwen3-ASR-0.6B-Cantonese-HK) · [GGUF](https://huggingface.co/koelony/Qwen3-ASR-0.6B-Cantonese-HK-GGUF)                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Pica Preview** (1.7B TTS)            | Text-to-speech and voice cloning. CER 1.79% on 35 colloquial prompts (stock Qwen3-TTS: 3.28%) | [GitHub](https://github.com/koelony/koel-tts-pica) · [BF16](https://huggingface.co/koelony/Pica-Qwen3-TTS-1.7B-Cantonese-HK-Preview) · [About](https://koelony.com/tts/)                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Elanus-1** (0.6B embedding)          | Text embeddings for search and RAG. 80.28/100 on our HK-Bench (Qwen3-Embedding-4B: 78.82)     | [GitHub](https://github.com/koelony/koel-embed-elanus) · [BF16](https://huggingface.co/koelony/Elanus-1-Harrier-0.6B-Embedding-Cantonese-HK) · [GGUF](https://huggingface.co/koelony/Elanus-1-Harrier-0.6B-Embedding-Cantonese-HK-GGUF) · [ONNX](https://huggingface.co/koelony/Elanus-1-Harrier-0.6B-Embedding-Cantonese-HK-ONNX) · [MLX 8-bit](https://huggingface.co/koelony/Elanus-1-Harrier-0.6B-Embedding-Cantonese-HK-MLX-8bit) · [6-bit](https://huggingface.co/koelony/Elanus-1-Harrier-0.6B-Embedding-Cantonese-HK-MLX-6bit) · [About](https://koelony.com/embedding/) |

The speech recognition models are used by **[Munia](https://koelony.com/munia/)** ([GitHub](https://github.com/koelony/munia)) — free, open-source voice typing for **macOS, Windows, and Android** (run models on-device, connect your devices via **[KoelRelay](https://koelony.com/relay/)** ([GitHub](https://github.com/koelony/koel-relay)), or use hosted **[Koelony Cloud](https://koelony.com/cloud/)** with no model setup) — and by
**[Koel](https://koelony.com/koel/)** ([GitHub](https://github.com/koelony/koel)), a Chrome extension that turns Cantonese voice messages in WhatsApp Web into text. The Qwen3-ASR GGUFs are also compatible with
[transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) / [Hex](https://github.com/anomalyco/hex) (macOS) via
single-file builds in `transcribe-cpp/`.

### In the nest 孵緊

Tone & Jyutping judge · G2P (characters → Jyutping) · HK-Bench (our Cantonese text benchmark) ·
tiny on-device ASR.

<sub>Made in Hong Kong 香港製造 · Models released under Apache-2.0, except Elanus-1, which is under MIT.</sub>
