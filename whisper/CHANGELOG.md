# Changelog

## 3.10.0

- Update wyoming-faster-whisper from 3.12.0 to 3.13.0
- With `sherpa_streaming` turned on, Hungarian, Italian, Dutch, Polish, Portuguese and Romanian now keep the Fluid Speech Pro model instead of switching to Whisper, as do Bulgarian and Slovak on systems with less than 5 GB of memory. These languages have no streaming model, and Whisper was much less accurate: on short Polish commands Whisper got 23-25% of words wrong, against 3% or less for Fluid Speech Pro. English, German, Spanish and French still use their streaming models. If you use one of these languages with `sherpa_streaming`, the first command after updating downloads Fluid Speech Pro (about 800 MB)
- A `custom_model` from Hugging Face with `custom_model_type` set to `sherpa` now also loads when the repository has no int8 files
- Update onnx-asr from 0.12.0 to 0.13.0, used for Russian, Lithuanian, and Bulgarian and Slovak on systems with enough memory
- Update ctranslate2 to 4.9.3 and sherpa-onnx to 2.0.4
- Say in the documentation which languages `sherpa_streaming` affects

## 3.9.0

- Update wyoming-faster-whisper from 3.11.1 to 3.12.0. That release speeds up its `qwen3-asr` library, which the app does not offer, so the app works the same as 3.8.0

## 3.8.0

- Update wyoming-faster-whisper from 3.10.1 to 3.11.1
- English, German, Spanish, French, Hungarian, Italian, Dutch, Polish, Portuguese and Romanian now use the Fluid Speech Pro model when `model` and `stt_library` are left on `auto` (the defaults). It is a fine-tune of parakeet v3, and replaces parakeet v2 for English, parakeet v3 for the other languages, and Whisper for French. Bulgarian and Slovak use it instead of parakeet v3 on systems with less than 5 GB of memory
- The first start after updating downloads it (about 800 MB). If `local_files_only` is turned on, turn it off for that first start
- On short voice commands in 13 languages, it got about half as many words wrong as parakeet v3 (4.7% against 9.4%), and far fewer with loud background noise (12.2% against 27.0%). In English it matched parakeet v2 on clean recordings and did better with noise. On a Raspberry Pi 5 a command takes about the same time as before (about 0.35 s), with about the same memory
- To keep the previous model, set `model` to `custom`, `custom_model` to `sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8` (English) or `sherpa-onnx-nemo-parakeet-tdt-0.6b-v3-int8`, and `custom_model_type` to `sherpa`
- With `sherpa_streaming` turned on, French now uses its streaming Kroko model, like English, German and Spanish
- Backups no longer include downloaded Whisper and other models. Since 3.7.0 they had been included by mistake; they are downloaded again when needed

## 3.7.1

- Update wyoming-faster-whisper from 3.10.0 to 3.10.1. That release fixes a startup error in its standalone Docker image; the app was not affected and works the same as 3.7.0

## 3.7.0

- Update wyoming-faster-whisper from 3.9.1 to 3.10.0
- German, Spanish, Hungarian, Italian, Dutch, Polish, Portuguese and Romanian now use the parakeet v3 model instead of Whisper when `model` and `stt_library` are left on `auto` (the defaults). It downloads about 650 MB the first time it is used
- Bulgarian and Slovak use the Canary model when the system has at least 5 GB of memory (it uses about 1.8 GB and downloads about 1 GB), and parakeet v3 otherwise
- On short voice commands in these ten languages, 6.5% of words came out wrong on average, against 27.9% for `base-int8` and 40.9% for `tiny-int8`, the Whisper models they replace. On a Raspberry Pi 5 a command took 0.4–0.7 s instead of 3.5 s
- Lithuanian uses the LT_ausys model instead of Whisper. It is more accurate than even a Lithuanian fine-tune of Whisper, and about 19 times faster on a laptop CPU
- These models ignore `initial_prompt` and `whisper_task: translate`. To keep using either with one of these languages, set `stt_library` to `faster-whisper`. If you chose a specific Whisper model in `model`, nothing changes
- With `sherpa_streaming` turned on, German and Spanish use their streaming Kroko models, and Hungarian, Italian, Dutch, Polish, Portuguese and Romanian stay on Whisper
- The parakeet models (`sherpa` library) no longer keep CPU cores busy after a transcript, which slowed down other work on the same machine. 3.6.1 fixed this for `onnx-asr` only
- Speech recognition uses one thread per physical CPU core instead of always four, which is faster on machines with more than four cores. A Raspberry Pi still uses four
- Backups no longer include downloaded sherpa models such as parakeet. They are downloaded again when needed
- Update speech recognition components: wyoming 1.12.0, transformers 5.23.0, onnx-asr 0.12.0, sherpa-onnx 2.0.3, PyTorch 2.15.0, CTranslate2 4.9.1, FunASR 1.4.29. Starting with an already downloaded Whisper model is about 0.7 s faster
- Update the Debian trixie base image

## 3.6.1

- Update wyoming-faster-whisper from 3.9.0 to 3.9.1
- Custom models are offered for all of Whisper's languages again. Since 3.6.0, a custom `onnx-asr`, `sherpa` or `funasr` model was only offered for its library's default languages (for example Russian only for `onnx-asr`), so a pipeline in another language could not select it
- The `onnx-asr` library no longer keeps CPU cores busy after a transcript, which slowed down other work on the same machine, such as a local LLM answering the command
- On x86-64 CPUs without x86-64-v2 support (often a virtual machine with CPU type `kvm64`), the app now stops at startup with a message explaining how to fix it, instead of crashing with a NumPy error

## 3.6.0

- Update wyoming-faster-whisper from 3.5.0 to 3.9.0
- Only advertise the languages the selected speech-to-text library can transcribe. With the library set to `auto` (the default), every Whisper language is still available
- Make Cantonese reachable from Home Assistant pipelines (advertised as `zh-HK`)
- Warn at startup when the configured language is not supported by the selected library, and fall back to auto-detection instead of failing when a language code is unusable
- Streaming sherpa models no longer cut off the last word or two of a command
- Start without internet access when the model is already downloaded
- Stopping the app during a first model download no longer leaves a broken model behind that fails to load on every later start
- Warn at startup when an initial prompt is used with a Distil-Whisper model, which these models do not support
- Update speech recognition components: wyoming 1.11.0, onnxruntime 1.32.0, sherpa-onnx 1.13.8, CTranslate2 4.9.0, FunASR 1.4.27
- Update the Debian trixie base image
- The app is now built from [home-assistant/app-whisper](https://github.com/home-assistant/app-whisper) and its signed image is published to GitHub Container Registry

## 3.5.3

- Shut down cleanly when the app is stopped
- Leave the "Starting" state faster by checking readiness every 5 seconds
  during startup

## 3.5.2

- Update speech recognition components to their latest versions
- Disable ONNX Runtime telemetry: newer versions send usage data to a
  Microsoft server by default, this app keeps it turned off

## 3.5.1.

- Upgrade base image to trixie

## 3.5.0

- Bump torch to avoid regression: https://github.com/pytorch/pytorch/issues/146792
- Use `find_spec` to avoid importing modules for backend check

## 3.4.1

- Add `vad_clip` option to enable VAD clipping of audio before processing (faster processing for many backends, may not work on Pi 4)
- Bump `pysilero-vad` to use GGML version (with `GGML_NATIVE=OFF`)

## 3.3.2

- Add `libgomp1` so `torch`/`torchaudio` can load again, fixing the startup crash loop introduced in 3.3.1

## 3.3.1

- Ensure zh/yue/ja/ko default to FunASR
- Add `local_files_only` option to stay offline once models are downloaded
- Add FunASR speech-to-text backend defaulting to `FunAudioLLM/SenseVoiceSmall` (`@LauraGPT`)
  - Non-autoregressive and notably faster than Whisper; supports English, Chinese, Cantonese, Japanese, and Korean well
- Fix streaming sherpa cutting off the end of utterances (add tail padding before flushing)
- Default streaming sherpa to the Kroko 2025 zipformer models (mixed-case, punctuated, much better accuracy than the old LibriSpeech model); adds `de`/`es`/`fr` defaults
- Use `--beam-size` for streaming sherpa decoding (beam search when > 1, greedy otherwise)

## 3.2.0

- Fix transformers language
- Add initial prompt to transformers
- Add `--whisper-task` which can be set to "translate" instead of "transcribe" (`@M4TH1EU`)
- Add `--sherpa-streaming` to prefer streaming models (`@pkrahmer`)
- Bump `onnx-asr` to 0.11.0 (supports `istupakov/canary-1b-v2-onnx`)

## 3.1.0

- Fix model selection for language
- Prefer Parakeet only for English (detection fails for other languages)
- Add missing `onnx_asr` dependency

## 3.0.1

- Add support for `sherpa-onnx` and Nvidia's parakeet model
- Prefer parakeet model in `auto`
- Add support for GigaAM for Russian
- Add `stt_library` option to choose backend

## 2.6.0

- Upgrade to Debian bookworm
- Add support for HuggingFace transformers Whisper models

## 2.5.0

- Added configuration mapping to access local models.
- Updated documentation about `custom_model` usage.

## 2.4.0

- Add "auto" for model and beam size (0) to select values based on CPU

## 2.3.1

- Move `turbo` down the list closer to `large` to avoid confusion

## 2.3.0

- Bump `wyoming-whisper` to 2.3.0 (`faster-whisper` to 1.1.0)
- Supports model `turbo` for faster processing

## 2.2.0

- Bump `wyoming-whisper` to 2.2.0 (`faster-whisper` to 1.0.3)

## 2.1.2

- Fix excluding models files from backup

## 2.1.1

- Exclude `data/models*` files from backup

## 2.1.0

- Add distil-large-v3 `model` option

## 2.0.0

- Add more models for `model` option
- Add "custom" option for `model` that will use `custom_model` instead
- Add `custom_model` that can be a path to a model directory or HuggingFace Hub model ID
- Use faster-whisper PyPI package
- Add `initial_prompt` for helping with unusual words (see: https://github.com/openai/whisper/discussions/963)

## 1.0.2

- Convert error to warning for CPUs not supporting AVX instructions

## 1.0.1

- Handle unsupported CPU configurations

## 1.0.0

- Upgrade to `wyoming-whisper` 1.0.1
- Allow multiple languages to be used simultaneously without restart

## 0.2.1

- Exclude `*.bin` model files from backup

## 0.2.0

- Hash model files at startup to detect bad downloads
- Fix "auto" language

## 0.1.1

- Enable Wyoming protocol discovery

## 0.1.0

- Initial release
