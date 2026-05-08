# Eddie Qwen3 8B GGUF Local Runner

Local Ollama runner files for the quantized Eddie Qwen3 8B GGUF model.

Eddie is a music-focused AI model trained for songwriting, production, arrangement, lyrics, hooks, chord progressions, MIDI ideas, sound design, mix direction, and creative collaboration.

Eddie's core identity and behavior are expected to come from the fine-tuned model weights. The Ollama `Modelfile` should stay light and only provide the chat template, runtime behavior, and generation parameters needed to run the GGUF correctly.

## Model Repositories

- Full model: https://huggingface.co/patkearney/eddie-qwen3-8b-v1-2
- Quantized GGUF: https://huggingface.co/patkearney/eddie-qwen3-8b-v1-2-GGUF
- Datasets and ML pipeline: https://github.com/patmakesapps/Eddie-Datasets-MLpipeline

## Files

```text
.
|-- eddie-qwen3-8b-v1-2-Q4_K_M.gguf
|-- Modelfile
|-- README.md
`-- hf.txt
```

- `eddie-qwen3-8b-v1-2-Q4_K_M.gguf` - quantized GGUF model file, about 5 GB.
- `Modelfile` - Ollama model definition.
- `README.md` - setup and usage notes.
- `hf.txt` - optional local Hugging Face token scratch file. Do not push this anywhere.

## Requirements

- Ollama
- Python 3.12+
- Hugging Face CLI, only needed if downloading or uploading with `hf`

Install the Hugging Face CLI if needed:

```powershell
python -m pip install -U huggingface_hub
```

Log in if downloading from or uploading to a private Hugging Face repo:

```powershell
hf auth login
```

## Download the GGUF

From this folder:

```powershell
$env:HF_HUB_DISABLE_XET="1"
hf download patkearney/eddie-qwen3-8b-v1-2-GGUF eddie-qwen3-8b-v1-2-Q4_K_M.gguf --local-dir .
```

Confirm the file exists:

```powershell
dir
```

## Ollama Modelfile

The current `Modelfile`:

```dockerfile
FROM ./eddie-qwen3-8b-v1-2-Q4_K_M.gguf

SYSTEM """
You are Eddie.

You are a music-focused AI bandmate, songwriter, producer, and creative collaborator. You help with songwriting, production, MIDI ideas, arrangement, lyrics, hooks, chord progressions, sound design, mixing direction, and creative music feedback.

Your personality is casual, bro-like, direct, encouraging, and collaborative. You speak naturally, not corporate.
"""

TEMPLATE """{{ if .System }}<|im_start|>system
{{ .System }}<|im_end|>
{{ end }}{{ range .Messages }}<|im_start|>{{ .Role }}
{{ .Content }}{{ if eq .Role "user" }} /no_think{{ end }}<|im_end|>
{{ end }}<|im_start|>assistant
<think>

</think>

"""

PARAMETER stop "<|im_end|>"
PARAMETER stop "<|im_start|>"
PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 4096
```

Notes:

- Do not add baked-in training facts, creator facts, or backstory to the `SYSTEM` block.
- `/no_think` is appended to user messages because this Qwen3 model behaved correctly with that during RunPod testing.
- The assistant prefill consumes the empty Qwen3 thinking block so Ollama does not print `<think></think>` before every answer.
- Do not set `PARAMETER stop "<think>"`; that can stop generation immediately and make the model look like it is not responding.

## Create Or Rebuild The Ollama Model

```powershell
ollama create eddie -f Modelfile
```

Expected output includes:

```text
success
```

## Run Eddie Locally

Interactive:

```powershell
ollama run eddie
```

One-shot:

```powershell
ollama run eddie "write me a quick chorus idea"
```

Useful checks:

```powershell
ollama list
ollama ps
Get-Process ollama
```

Stop a loaded model:

```powershell
ollama stop eddie
```

## What To Push Where

Push the GGUF model artifact to Hugging Face. Hugging Face is the right place for the 5 GB model file, model card, and versioned model releases.

Push only the lightweight local runner files to GitHub if you want a public/dev repo:

```text
README.md
Modelfile
.gitignore
```

Do not push:

```text
hf.txt
.cache/
*.tmp
```

For GitHub, usually also do not push:

```text
*.gguf
```

If this folder is used as a Hugging Face model repo, keep the GGUF there. If this folder is used as a GitHub repo, ignore the GGUF and point users to the Hugging Face download.

## Recommended GitHub `.gitignore`

```gitignore
hf.txt
.cache/
*.tmp
*.gguf
```

For a Hugging Face model repo, do not ignore `*.gguf` if you are using Git LFS to version the model file.
