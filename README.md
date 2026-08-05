<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/zn-llm_light.png">
  <img src="assets/zn-llm_dark.png" alt="ZN-LLM logo" width="210">
</picture>

# ZN-LLM

### Your PC Is Enough.

**A native LLM desktop app and a local API server, in one portable Rust executable.**
Large language models running at full speed on an ordinary laptop GPU, entirely offline,
entirely yours.

[![Version](https://img.shields.io/github/v/release/zncodex/zn-llm?style=flat-square&color=1f6feb&label=version)](https://github.com/zncodex/zn-llm/releases/latest)
[![Status](https://img.shields.io/badge/status-active%20development-f0883e?style=flat-square)](#project-status-and-feedback)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#requirements)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-CE412B?style=flat-square&logo=rust&logoColor=white)](#what-zn-llm-is)
[![Local and offline](https://img.shields.io/badge/inference-100%25%20local-2ea44f?style=flat-square)](#privacy)
[![Local API](https://img.shields.io/badge/API-local%20REST%20%2B%20streaming-412991?style=flat-square)](#use-it-from-your-own-code)
[![Benchmark](https://img.shields.io/badge/speed-up%20to%2068.1%20tok%2Fs%20on%208%20GB-2ea44f?style=flat-square)](#performance)
[![License](https://img.shields.io/badge/license-Community-555?style=flat-square)](LICENSE)
[![Discussions](https://img.shields.io/badge/feedback-GitHub%20Discussions-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/zncodex/zn-llm/discussions)

<br>

![ZN-LLM desktop app: local chat, model browser and live memory budget](assets/zn-llm.png)

</div>

<br>

## What ZN-LLM Is

One executable that turns your PC into a private LLM workstation:

- **A chat application.** Native Windows app, saved conversations, streamed answers, attached
  text and source files, six interface languages.
- **A model manager.** Search Hugging Face from inside the app, see which quantizations
  actually fit your machine, download with resume.
- **A local API server.** A standard REST and streaming API on `127.0.0.1`, so your editor,
  CLI tools and agent frameworks can use it after a base-URL change and nothing else.

Written in Rust and compiled to native code, so the application itself costs you almost nothing
and the hardware goes to the model. Your conversations and your models never leave the machine.

## Who It's For

- **Developers who will not send their code to a vendor.** A private coding assistant that
  answers from your own machine.
- **Anyone told their PC is not enough.** Mid-range laptops and 8 GB cards are the target,
  not the compromise.
- **Work that cannot leave the building.** Air-gapped machines, unreliable connections,
  confidential material, or a client contract that forbids third-party processing.

## Highlights

| Capability | What it means in practice |
|---|---|
| **Fits your GPU automatically** | ZN-LLM measures your actual hardware and the actual model file, then picks a configuration that fits before the model is ever started, so a bad fit never becomes a crash halfway through loading. |
| **Largest usable context, not a guess** | Instead of a fixed default, it works out how much context your machine can really carry for the model you picked, and tells you what it admitted. |
| **Fast, and streamed all the way** | Time-to-first-text is a first-class metric here, and text appears as it is produced instead of in bursts, in the app and over the API alike. See [Performance](#performance). |
| **Stays responsive** | Long answers and huge code blocks keep the window smooth, with no Windows *Not Responding* halfway through a reply. |
| **Autocomplete keeps working during chat** | A latency-sensitive completion request stays served even while a chat generation is already streaming. |
| **Bring your own files** | Drop a text or source file into the chat and its contents travel with the prompt. |
| **Two model formats** | Quantized **GGUF** files and publisher **Safetensors** checkpoints, both from Hugging Face or from your own disk. |

## Performance

Measured on a Lenovo 82RF laptop: Intel **i7-12700H**, **RTX 3070 Laptop GPU (8 GiB)**, 15.73 GB
RAM, through the app itself, in the streamed chat you actually use.

Every speed below is the inference runtime's own counter, never a token count divided by a
stopwatch. **Answer speed** is how fast text appears once it starts; **per token** is the same
figure as the wait between two words; **time to first token** is the pause before the first one.
On a local machine that pause is the whole of what "feels fast" means, and it is why this
application reports it in milliseconds under every answer.

**The prompts are published with the numbers**, because a time to first token is mostly a
measurement of the prompt, and a figure nobody can reproduce is not a figure:

| Prompt | Cap | Answer |
|---|---|---|
| *In one sentence, what is a hash table used for?* | 24 | about 20 tokens |
| *Explain what a B-tree is, in three sentences.* | 128 | 87 to 110 tokens |

Context 4 096, autocomplete slot off, second turn, rested card. Re-measured 2026-08-05 through
the application's own HTTP endpoint. A longer answer costs roughly 10 % on some models and
nothing on others; where the two differ, both are stated below.

### A 20b Model on an 8 GB Card

`gpt-oss-20b` is 11.3 GB. The card is 8 GiB. It runs anyway, and it runs *fast*, because what
does not fit is served from system RAM, and only that part. This is the result the whole
application exists for, and it is published in both of the formats the model ships as.

<table width="100%">
<thead>
<tr>
<th align="left">Model</th>
<th align="left">Format</th>
<th align="right">Size on disk</th>
<th align="left">Where it runs</th>
<th align="right">Answer speed</th>
<th align="right">Per token</th>
<th align="right">Time to first token</th>
</tr>
</thead>
<tbody>
<tr>
<td><b><code>gpt-oss-20b</code></b></td>
<td>GGUF MXFP4<br><sub>quantized single file</sub></td>
<td align="right">11.3 GB</td>
<td>GPU and CPU together</td>
<td align="right"><b>57.9 tok/s</b></td>
<td align="right"><b>17.3 ms</b></td>
<td align="right"><b>70 ms</b></td>
</tr>
<tr>
<td><b><code>gpt-oss-20b</code></b></td>
<td>Safetensors<br><sub>publisher checkpoint folder</sub></td>
<td align="right">12.8 GB</td>
<td>GPU and CPU together</td>
<td align="right">43.2 tok/s</td>
<td align="right">23.1 ms</td>
<td align="right">38 ms</td>
</tr>
</tbody>
</table>

**70 ms to the first word, on a model half again the size of the card.** Over a hundred tokens
the same file settles at 51.2 tok/s, and it holds that whatever the machine has been doing:
51.15 on a loaded machine and 51.15 on a freshly restarted one.

That steadiness is the quantized file's real advantage over the checkpoint folder, whose weights
are streamed rather than resident and so depend on what the operating system has cached.

### The Same Card, Other Models

Nothing above is tuned to one checkpoint. The same measurement, on models of a different family
and a different size, one under the card and one well over it.

<table width="100%">
<thead>
<tr>
<th align="left">Model</th>
<th align="left">Format</th>
<th align="right">Size on disk</th>
<th align="left">Where it runs</th>
<th align="right">Answer speed</th>
<th align="right">Per token</th>
<th align="right">Time to first token</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>ornith-1.0-9b</code></td>
<td>GGUF Q4_K_M</td>
<td align="right">5.2 GB</td>
<td>entirely on the GPU</td>
<td align="right"><b>68.1 tok/s</b></td>
<td align="right">14.7 ms</td>
<td align="right">448 ms</td>
</tr>
<tr>
<td><code>Ornith-1.0-35B</code></td>
<td>GGUF UD-Q2_K_XL</td>
<td align="right">11.4 GB</td>
<td>GPU, plus 15 layers on the CPU</td>
<td align="right">54.3 tok/s</td>
<td align="right">18.4 ms</td>
<td align="right">139 ms</td>
</tr>
</tbody>
</table>

A model that fits VRAM outright is the easy case: **68.1 tok/s**, nothing crossing the bus.

The 35b is the more interesting row. Four times the parameters, eleven gigabytes against an
eight gigabyte card, fifteen feed-forward layers pushed to the CPU, and it still answers at
**54.3 tok/s**. The split was chosen by measuring that file against that card, not from a
preset, and the figure has been reproduced on a freshly restarted machine.

### Impossible Level: A 120b Checkpoint, on This Laptop

<table width="100%">
<thead>
<tr>
<th align="left">Model</th>
<th align="left">Format</th>
<th align="right">Weights on disk</th>
<th align="right">This machine has</th>
<th align="right">Answer speed</th>
<th align="right">Per token</th>
<th align="right">Opens in</th>
</tr>
</thead>
<tbody>
<tr>
<td><b><code>gpt-oss-120b</code></b></td>
<td>Safetensors MXFP4<br><sub>15 shards, 128 experts</sub></td>
<td align="right"><b>61 GB</b></td>
<td align="right">8 GiB VRAM<br>15.7 GB RAM</td>
<td align="right"><b>1.5 tok/s</b></td>
<td align="right">685 ms</td>
<td align="right">1.2 min</td>
</tr>
</tbody>
</table>

**Sixty-one gigabytes of weights, on a machine with fifteen and a half gigabytes of memory.**
Four times more model than the whole system can hold, and nearly eight times more than the card.
It opens in a minute and answers correctly.

It is not fast, and nothing here will pretend otherwise: **1.5 tok/s**, about two thirds of a
second per word. It is a model you ask a hard question and come back to, not one you chat with.
But the alternative on this hardware is not a slower answer. It is no answer at all, and a
message telling you to buy a bigger card.

The reason it runs is that the parts are moved, not the model. A mixture-of-experts checkpoint
activates four of its 128 experts per token; ZN-LLM ranks them from your actual prompt, keeps
the ones that earn their place resident, and streams the rest, so what crosses the bus is the
fraction that is needed rather than the sixty-one gigabytes that exist.

## Why I Built This

I am a solo developer, and ZN-LLM exists because capable local LLMs had quietly become a hardware
privilege. The guides assume a 24 GB card, the defaults assume a workstation, and anyone on a
mid-range laptop is told to pay for the cloud or settle for a toy model.

A medium-sized model should run properly on a medium-sized PC. That is why the numbers above
were taken on an ordinary 8 GiB laptop rather than on hardware most readers will never buy.

One person, one laptop, no company behind it.

## Download and Run

<div align="center">

### **[→ Download the latest release](https://github.com/zncodex/zn-llm/releases/latest)**

</div>

Unzip it anywhere, run `zn-llm.exe`, pick a model in the built-in browser and start chatting.
Fully portable: the runtime is already inside, so there is nothing to install and nothing left
running in the background. Delete the folder and ZN-LLM is gone, together with everything it
ever wrote.

Version, file size, SHA-256 checksums and the notes for that build are on the
[release page](https://github.com/zncodex/zn-llm/releases/latest).

## Use It From Your Own Code

ZN-LLM serves a local HTTP API on `http://127.0.0.1:8080`. The request and response shapes are
the standard ones your client already speaks, and on loopback the API key is optional, so most
tools need nothing more than a base-URL change.

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-oss-20b-MXFP4",
    "stream": true,
    "messages": [{"role": "user", "content": "Explain B-trees in three sentences."}]
  }'
```

Streaming from plain Python, with no SDK at all:

```python
import json, requests

with requests.post(
    "http://127.0.0.1:8080/v1/chat/completions",
    json={
        "model": "gpt-oss-20b-MXFP4",
        "stream": True,
        "messages": [{"role": "user", "content": "Write a Rust function that reverses a string."}],
    },
    stream=True,
) as response:
    for line in response.iter_lines():
        if line.startswith(b"data: ") and line[6:] != b"[DONE]":
            delta = json.loads(line[6:])["choices"][0]["delta"]
            print(delta.get("content", ""), end="", flush=True)
```

### Endpoints

| Purpose | Routes |
|---|---|
| Chat and completions | `/v1/chat/completions`, `/v1/responses`, `/v1/messages`, `/api/chat`, `/api/generate` |
| Installed models | `/v1/models`, `/v1/models/{id}`, `/api/tags`, `/api/show`, `/api/ps` |
| Embeddings | `/v1/embeddings`, `/api/embed`, `/api/embeddings` |
| Token counting | `/v1/messages/count_tokens` |
| Code completion (FIM) | `/infill`, `/v1/completions` |
| Fit and context planning | `/v1/fit`, `/v1/context/hint` |
| Operations | `/healthz`, `/metrics`, `/openapi.json`, `/api/version` |

Enough for editor assistants, CLI tools, agent frameworks and notebooks. Point them at the
local base URL and your data stays on your desk. The live schema is served at `/openapi.json`.

## Models

ZN-LLM runs quantized **GGUF** files and publisher **Safetensors** checkpoints, from Hugging
Face or from your own disk. Bring the families you already use: Qwen, GPT-OSS, Llama, Mistral,
Gemma, Phi, DeepSeek and other supported architectures, including Mixture-of-Experts models.

Instead of a hardcoded catalog, the model browser reads live from Hugging Face and evaluates
each quantization against *your* GPU, *your* RAM and *your* context needs.

## Privacy

- Inference is local. Prompts, files and answers are processed on your machine.
- No account, no sign-in, no usage telemetry.
- The API binds to loopback; opening it further is an explicit choice you make.
- Chats, models and settings live in a data directory you control and can move or delete.
- The only outbound traffic is what you ask for: model and runtime downloads, and the optional
  in-chat **Web** lookup, which is off until you switch it on per conversation.

## Requirements

- Windows x86-64.
- An NVIDIA GPU with a current driver for CUDA acceleration, or CPU-only, which also works.
- 8 GB VRAM is a comfortable target. Less still runs smaller models, more runs bigger ones.
- Free system RAM matters as much as VRAM: close what you are not using before a large model.
- About 700 MB of disk for the application and its runtime, plus whatever your models need.
  That last part is the real constraint.

## Known Limitations

Stated plainly, because finding them out yourself later is worse:

- **Windows x86-64 only.** There is no macOS or Linux build today.
- **One NVIDIA GPU** is used for acceleration. A second card adds nothing, and a non-NVIDIA GPU
  falls back to CPU execution.
- **Attached images are not interpreted by the model.** Text and source files are read and
  travel with the prompt; an image is noted but not seen.
- **The executable is not yet Authenticode-signed**, so Windows SmartScreen may warn on first
  launch. Choose **More info → Run anyway**, after checking the SHA-256 published with the
  [release](https://github.com/zncodex/zn-llm/releases/latest).
- **The published numbers are from one reference laptop.** Treat them as a data point, not as a
  promise about your machine.

## FAQ

<details>
<summary><b>Will it run on 8 GB of VRAM? On 6 GB? CPU only? What about a bigger card?</b></summary><br>

All of them. Low-VRAM hardware is the design target: ZN-LLM measures what your machine can
carry and admits a configuration that fits, including CPU-assisted and CPU-only paths for
smaller models. Nothing is tuned to a fixed card size either, so a larger GPU is spent rather
than ignored: more of the model stays resident and more context gets admitted.
</details>

<details>
<summary><b>Can I point my existing tools at it instead of a cloud API?</b></summary><br>

Yes. If your client speaks the standard `/v1` chat-completions REST shape, change its base URL
to `http://127.0.0.1:8080` and change nothing else. Streaming, embeddings, token counting and
code infill are all served locally.
</details>

<details>
<summary><b>How is it different from other local LLM apps?</b></summary><br>

It is a native Rust application with a native interface, and it decides what to load from exact
measurements of your hardware and the model file instead of coarse defaults.
[Performance](#performance) shows what that produces.
</details>

<details>
<summary><b>Where is the source code?</b></summary><br>

ZN-LLM is distributed as a compiled Windows application, not as an open-source project.
Releases ship with per-file SHA-256 hashes so you can verify exactly what you downloaded.
</details>

<details>
<summary><b>Is it free?</b></summary><br>

Free for one developer working independently, on their own behalf and their own projects.
Team, company and organizational use requires a paid Commercial License. See
[LICENSE](LICENSE), whose terms control.
</details>

<details>
<summary><b>Are my chats sent anywhere?</b></summary><br>

No. There is no telemetry and no account. Everything stays in your local data directory.
</details>

## Project Status and Feedback

**ZN-LLM is under active development by one person.**
It is used daily on the machine it was built on, but the range of Windows installs, drivers,
GPUs and model files in the world is far wider than one laptop. So you may still meet a rough
edge: a glitch in the interface, a model that refuses to load, a number that looks wrong, or a
request that fails without explaining itself well.

If that happens, please report it. One reproducible report is worth more than a hundred silent
uninstalls, and it is how the next build gets better.

<div align="center">

### **[→ Report it in GitHub Discussions](https://github.com/zncodex/zn-llm/discussions)**

</div>

A report that gets fixed quickly usually carries:

- the ZN-LLM version, from **Settings**, and your Windows version;
- your GPU and driver version, or *CPU only*;
- the model and quantization, for example `gpt-oss-20b MXFP4`, and the context length you asked for;
- what you did, what you expected, and what happened instead;
- the last lines of `zn-llm-data\zn-llm.log`.

Questions and feature requests belong in Discussions too. **Security problems do not.** Report
those privately, as described in [SECURITY.md](SECURITY.md).

## License

See [LICENSE](LICENSE), the ZN-LLM Community License. Free for one independent developer; team,
company, employee, contractor and organization-benefiting use requires a paid Commercial
License. Being the only person who runs it does not make that use independent. The terms in
that file control.

Commercial licensing: **zncodex@gmail.com**

<br>

---

## Support the Project

If ZN-LLM saves you time, GPU headaches or cloud tokens, you can support its development
directly. Every contribution goes straight into keeping this work independent.

<div align="center">

<a href="https://www.paypal.com/paypalme/zncodex">
  <img src="https://img.shields.io/badge/Donate%20with%20PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal" height="44">
</a>

</div>

<br>

---

<p align="center">
<sub>
<code>local-llm</code> <code>offline-ai</code> <code>private-ai</code>
<code>on-device-inference</code> <code>self-hosted</code> <code>inference-server</code>
<code>gguf</code> <code>safetensors</code> <code>quantization</code> <code>low-vram</code>
<code>mixture-of-experts</code> <code>streaming</code> <code>huggingface</code>
<code>coding-assistant</code> <code>desktop-app</code> <code>windows</code> <code>rust</code>
</sub>
</p>

<p align="center">
<sub>Copyright &copy; 2026 zncodex. All rights reserved.</sub>
</p>
