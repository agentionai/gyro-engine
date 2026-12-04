<p align="center">
  <img src="media/hero.png" alt="Gyro Engine: our own inference engine and app for Strix Halo. Chat, code and serve open models on your own machine." width="100%">
</p>

<p align="center">
  <a href="#why-gyro-engine"><b>Why</b></a> &nbsp;·&nbsp;
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#whats-inside"><b>What's inside</b></a> &nbsp;·&nbsp;
  <a href="#use-it-from-other-apps"><b>Other apps</b></a> &nbsp;·&nbsp;
  <a href="#what-you-need"><b>What you need</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/agentionai/gyro-engine/releases"><b>Releases</b></a> &nbsp;·&nbsp;
  <a href="#support"><b>Support</b></a>
</p>

<p align="center">
  <img alt="Public beta" src="https://img.shields.io/badge/status-public%20beta-ffb020?style=flat-square&labelColor=111110">
  <img alt="Linux x86_64" src="https://img.shields.io/badge/linux-x86__64-f4efe4?style=flat-square&labelColor=111110">
  <img alt="GPU gfx1151" src="https://img.shields.io/badge/gpu-gfx1151-ff6b2c?style=flat-square&labelColor=111110">
  <img alt="No ROCm or Vulkan needed" src="https://img.shields.io/badge/ROCm%20%2F%20Vulkan-not%20needed-f4efe4?style=flat-square&labelColor=111110">
  <img alt="Models run locally" src="https://img.shields.io/badge/models-run%20locally-34d399?style=flat-square&labelColor=111110">
  <img alt="No account" src="https://img.shields.io/badge/account-none-34d399?style=flat-square&labelColor=111110">
</p>

**Your Strix Halo box, put to work: chat, a coding agent and an API for your tools, on our own engine built for this one
chip.** No account, no hosted models, no telemetry.

**Qwen3.8-Flash-Next, a 126B model, on your Strix Halo.** With 64 GB of unified memory,
[Gyro-L](https://huggingface.co/agentionai/Qwen3.8-Flash-Next-Gyro-GGUF) fits, and its answers stay closer to the
original model's than a standard 4-bit version's (ggml-org IQ4_NL), which needs more than 64 GB for its weights alone. With 128 GB, our larger
[AP files](https://huggingface.co/agentionai/Qwen3.8-Flash-Next-AP-GGUF) come closer still. Browse all our models on
[Hugging Face](https://huggingface.co/agentionai).

<details><summary>The numbers</summary>

GPU memory for the weights, and KL divergence to the original model on held-out text (lower is closer):
Gyro-L 50.2 GiB (53.9 GB) at 0.146; ggml-org IQ4_NL (a standard 4-bit quant) 68.2 GiB (73.2 GB) at 0.200; AP-Q4_K_XL
67.4 GiB (72.4 GB) at 0.107.

</details>

---

## Why Gyro Engine

- **An engine for one chip.** Not a wrapper around a general-purpose runtime: our own inference engine, written for the
  Strix Halo GPU (gfx1151) and its unified memory, with model files we make for it. **No ROCm or Vulkan to install:**
  it talks to the GPU through the kernel's amdgpu driver and ships its own GPU runtime.
- **Big models in your memory.** Our Gyro files shrink open models to fit, and the dial shows what fits **before** you
  download a byte. Inkling 2 Mini runs on any Strix Halo box; Qwen3.8-Flash-Next as Gyro-L on 64 GB, our AP files on 128 GB.
- **From a question to a coding agent.** Chat, attach long documents, run what the model writes in a sandbox, or point an
  agent at a folder. It asks before it changes things, unless you've already allowed that kind of change.
- **An open format.** Gyro files use a published tensor format: [byte-level specification and decoders in C and
  Python](https://gitlab.com/agentionai-group/agention-gyro), Apache-2.0, so any runtime can read them.
- **Private by default.** Models run on this machine. No account, no telemetry, chats saved here. The API listens on this
  machine only. [What goes over the network](#what-goes-over-the-network) is listed below.
- **The box is your AI server.** An OpenAI-compatible API with tool calling, for Marshall, your editor and your own scripts.

## One dial

Spin the outer ring to pick a model, the inner ring to pick how much it reads at once, and press the centre. The dial
shows what fits in your memory before anything downloads.

<p align="center">
  <img src="media/dial.webp" alt="The dial: the outer ring picks a model, the inner ring the context size" width="840">
</p>

## Install

```sh
curl -fsSL https://github.com/agentionai/gyro-engine/releases/latest/download/install.sh | sh
```

The installer needs no sudo and works inside your home folder. It's short; read it first if you like:

```sh
curl -fsSLO https://github.com/agentionai/gyro-engine/releases/latest/download/install.sh
less install.sh
sh install.sh
```

What it does:

1. **Checks** the machine: Linux x86_64, a gfx1151 GPU, and that your user can use it.
2. **Downloads** the AppImage from this repo's releases and checks its SHA-256 against the release manifest.
3. **Installs** to `~/.local/share/gyro-engine/app`, adds `gyro-engine` to `~/.local/bin` and a menu entry.

It downloads the manifest and the AppImage from GitHub, nothing else, and reports nothing back. The checksum guards
against a broken download; signed releases come later.

Two one-time steps need sudo, and the app tells you when: adding your user to the `render` group, and (for the biggest
models) the GPU memory kernel settings.

<table>
<tr><td><b>Update</b></td><td>Run the same line again. The previous version stays, so you can go back.</td></tr>
<tr><td><b>Pin a version</b></td><td><code>curl -fsSL …/install.sh | sh -s -- --version 0.1.0-beta.17</code></td></tr>
<tr><td><b>Uninstall</b></td><td><code>… | sh -s -- --uninstall</code> keeps your models, chats and settings; <code>--purge</code> removes them too.</td></tr>
<tr><td><b>By hand</b></td><td>Download the <code>.AppImage</code> from <a href="https://github.com/agentionai/gyro-engine/releases">Releases</a>, check it against its <code>.sha256</code>, <code>chmod +x</code>, run.</td></tr>
</table>

### Docker (headless machines)

On a box without a desktop, or if you'd rather not install an AppImage, run the same engine and interface in a
container. Open it from any computer on your home network. You need Docker Engine (not Docker Desktop).

```sh
mkdir -p ~/.local/share/gyro-engine ~/.config/gyro-engine ~/.cache/gyro-engine
docker run -d --name gyro-engine --restart unless-stopped \
  --network host --user "$(id -u):$(id -g)" \
  --device /dev/kfd --device /dev/dri \
  --group-add "$(getent group render | cut -d: -f3)" --group-add "$(getent group video | cut -d: -f3)" \
  -e HOME="$HOME" -e USER="$USER" \
  -v "$HOME/.local/share/gyro-engine:$HOME/.local/share/gyro-engine" \
  -v "$HOME/.config/gyro-engine:$HOME/.config/gyro-engine" \
  -v "$HOME/.cache/gyro-engine:$HOME/.cache/gyro-engine" \
  ghcr.io/agentionai/gyro-engine:0.1.0-beta.17

docker logs gyro-engine | grep "on your network"
```

Open one of the addresses it prints, for example `http://192.168.1.20:8091/?t=…`, and bookmark it. The `t=` part is your
key: without it nobody else on the network gets in. The `.local` name it also prints works where your network resolves
names.

- **It runs as you.** Models, settings and chats land in the same folders as the desktop app, owned by you.
- **It sees only what you mount.** To let the coding agent work in a folder, add `-v "$HOME/code/x:$HOME/code/x"`.
- **On your home network:** the interface on port 8091 (with the key) and the API on port 8090 (see
  [Use it from other apps](#use-it-from-other-apps)). It's plain HTTP, so use it on a network you trust. To keep both on
  the box only, add `-e GYRO_LISTEN=127.0.0.1`.
- **Update:** `docker pull` the new tag, then `docker rm -f gyro-engine` and run again. Your data stays.

The installer above tells you when a machine has no desktop and points you here.

#### Locked down

The engine doesn't need much. It runs with a read-only container filesystem, every Linux capability dropped, no
privilege escalation, and access to only two GPU device files. If you like to know exactly what a program can touch,
this is the setup for you.

```sh
mkdir -p ~/.local/share/gyro-engine ~/.config/gyro-engine ~/.cache/gyro-engine
docker run -d --name gyro-engine --restart unless-stopped \
  --network host --user "$(id -u):$(id -g)" \
  --read-only --cap-drop ALL --security-opt no-new-privileges \
  --device /dev/kfd --device /dev/dri/renderD128 \
  --group-add "$(getent group render | cut -d: -f3)" \
  -e HOME="$HOME" -e USER="$USER" \
  -v "$HOME/.local/share/gyro-engine:$HOME/.local/share/gyro-engine" \
  -v "$HOME/.config/gyro-engine:$HOME/.config/gyro-engine" \
  -v "$HOME/.cache/gyro-engine:$HOME/.cache/gyro-engine" \
  -v /data/models:/data/models:ro \
  ghcr.io/agentionai/gyro-engine:0.1.0-beta.17
```

What each part does:

- `--read-only`: the container's own filesystem can't be written. Only the three gyro-engine folders you mount
  (settings, conversations, downloads) are writable.
- `--cap-drop ALL` and `no-new-privileges`: no extra Linux privileges, and no way to gain them.
- `/dev/kfd` and one render node: the GPU and nothing else. No video group, not all of `/dev/dri`.
- `/data/models:ro`: your existing models, read-only. Change the path to your own folder.

**No network at all.** Swap `--network host` for `--network none` and the engine still loads and answers. Nothing
inside the container can reach the internet. Nothing outside it can reach the engine either, so this suits offline
batch work run through `docker exec`, for example:

```sh
docker exec gyro-engine node -e "fetch('http://127.0.0.1:8090/v1/models').then(r => r.text()).then(console.log)"
```

The interface and the API aren't reachable from your browser or other computers.

Good to know:

- Models must already be on disk. With `--network none`, nothing downloads. With `--network host`, downloads still
  work and go to `~/.local/share/gyro-engine`.
- A mounted models folder must hold the files themselves. Links that point outside the mounted folders don't work
  inside the container.
- `renderD128` is the usual name. On a machine with more than one GPU, check yours with `ls /dev/dri`.

<p align="center"><img src="media/facts.png" alt="Models run locally. 1 line to install. /v1 OpenAI-compatible API. No account." width="100%"></p>

## What's inside

### Ask for it. Watch it run.

Ask for a three.js scene, a chart or a React component and it runs **right next to the answer**, in a sandbox with no
network access: three.js, d3 and React ship inside the app, nothing loads from a CDN. Python runs in a WebAssembly
sandbox inside the app, offline, and sees only the documents you attached to that chat. Ask for a change and the model
can send just the changed lines instead of rewriting the whole thing.

<p align="center">
  <img src="media/chat.webp" alt="A prompt is typed, the answer streams in, and a three.js gyro spins in the preview pane" width="100%">
</p>

<table>
<tr>
<td width="50%" valign="top">
<img src="media/tile-preview.png" alt="Live previews: ask for it, watch it run" width="100%"><br>
<b>Previews you can keep.</b> Save any preview as a file that runs on its own, read its source, or export a sharp PNG.
</td>
<td width="50%" valign="top">
<img src="media/tile-agent.png" alt="Agent in a folder: it plans, it edits, you approve" width="100%"><br>
<b>A coding agent with brakes.</b> Point it at a folder: it plans, shows a card for each step, and asks before it
changes things unless you've already allowed that kind of change. File edits stay inside the folder. Commands it runs
(after asking) run on your machine with your user's permissions.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="media/tile-monitor.png" alt="Monitor: speed, memory, power and temperatures" width="100%"><br>
<b>Nothing hidden.</b> What's loaded, how fast it writes, memory, package power and temperatures, live (fans on supported boards). Press
<kbd>a</kbd> for the ambient view on a second screen.
</td>
<td width="50%" valign="top">
<img src="media/tile-apps.png" alt="Other apps: your tools, your engine" width="100%"><br>
<b>Your tools, your engine.</b> An OpenAI-compatible API with tool calling, on this machine. Marshall, pi, editors and your own scripts
use the model you loaded.
</td>
</tr>
</table>

**And more:** long documents (attach a PDF and see how much of the context it takes) · MCP servers and Agent Skills ·
thinking folded away · maths and markdown drawn as they stream.

## What goes over the network

- **Nothing at start or while idle.** No telemetry, no account, no background requests (checked with `strace` on the
  app: no connections at all).
- **Model downloads**, when you choose a model: files come from Hugging Face, which sees your IP address like any
  download.
- **Updates**: running the install line again. The app doesn't check for updates.
- **Tools you add yourself** (MCP servers) can reach the network; their calls ask you first unless you've allowed them.
- **Links** in answers open in your browser only after you confirm.
- **Incoming, Docker image only:** the interface and the API listen on your home network (see
  [Docker](#docker-headless-machines)). The desktop app listens on this machine only.

## Use it from other apps

The engine serves an OpenAI-compatible API at **`http://127.0.0.1:8090/v1`**, with streaming and tool calling. In the
desktop app it answers on this machine only.

**From other computers**, with the [Docker image](#docker-headless-machines): use the box's address, e.g.
`http://192.168.1.20:8090/v1`. Other computers can chat and list models; loading models and downloads stay with the box.
A key is optional, and recommended on a home network: add `-e GYRO_API_KEY=<a long random string>` to the `docker run`
command, and they send `Authorization: Bearer <key>`. Web pages in a browser can't use it either way.

**From a terminal**, with [Marshall](https://www.npmjs.com/package/@agentionai/marshall-cli), our coding agent:

```sh
npm i -g @agentionai/marshall-cli
marshall -p llamacpp --host http://127.0.0.1:8090 -m <model id>
```

**In your own code**, with [@agentionai/agents](https://www.npmjs.com/package/@agentionai/agents):

```sh
npm i @agentionai/agents
```

The app shows the exact commands for the model you have loaded, with pi and curl, in **Settings → Use with other apps**.

### Benchmarking tips

- **Drafted decoding is on by default** for models that ship a draft file. On the Flash-Next models it gives the same text at temperature 0, so turning it off (`"draft": false` in the load request) only changes speed. Measure both ways. For other models, compare with it off. In beta.16 and earlier, setting `thinking_budget` turned drafting off; update before comparing.
- **Repeated prompts reuse the cached prompt start**, so prefill looks much faster the second time. Start each test prompt differently.
- **Thinking models may spend a small `max_tokens` entirely on reasoning.** Give them room, and read both `content` and `reasoning_content`. To cap reasoning, set `thinking_budget` (0 turns it off).
- **Tool names** must match `[a-zA-Z0-9_-]{1,64}`, the OpenAI rule. Dots aren't allowed.
- **Big downloads:** sign in to Hugging Face first (Settings → Models & engine → Hugging Face sign-in, or `HF_TOKEN` in the environment for Docker). Anonymous downloads can be slow.

## What you need

| | |
|---|---|
| **Machine** | Ryzen AI Max (Strix Halo, gfx1151 GPU). Other GPUs aren't supported. |
| **System** | Linux x86_64 with glibc 2.39 or newer and the kernel's amdgpu driver with its compute interface (`/dev/kfd`). Tested on Ubuntu 26.04 LTS, kernel 7.0 ([details](#tested-setup)); the app checks the driver on first start and says what's missing. No ROCm, no Vulkan. |
| **GPU access** | Your user in the `render` group: `sudo usermod -aG render $USER`, then log out and in. The app checks this on first start. |
| **Memory** | The dial shows which models fit before you download. Inkling 2 Mini fits any Strix Halo box. The biggest ones need the GPU to address most of the memory: the app explains the two kernel parameters that raise it. Your call. |
| **Disk** | About 8 to 120 GB per model. Parts shared between models download once. |
| **Or Docker** | Docker Engine on the same kind of machine, for [the container](#docker-headless-machines). |
| **Optional** | FUSE 2 (`libfuse2t64` on Ubuntu) for a faster start. Without it, it still runs. |

## Known issues

- **Chromium sandbox on Ubuntu 24.04 and newer:** Ubuntu blocks the user namespaces it needs, so on those systems the app
  runs without Chromium's sandbox. Previews and the Python sandbox keep their own isolation (sandboxed frames, no network, no access to the
  app). An optional one-time setup that turns it back on is coming.
- No update check inside the app yet: run the install line again to update.
- More in the [changelog](https://github.com/agentionai/gyro-engine/releases).

## Not in this beta

- One model at a time: loading another replaces it.
- Reading images: the engine has no vision support yet.
- The desktop app is for this machine. To use it from other computers, run [the Docker image](#docker-headless-machines).

## Tested setup

We test on **Ubuntu 26.04 LTS with Linux kernel 7.0** and the amdgpu driver that comes with it. If you're setting up a box
for it, that's the surest route. Other distributions and kernels may well work, but we haven't tried them yet.

| Distribution | Kernel | Boxes | Status |
|---|---|---:|---|
| Ubuntu 26.04 LTS | 7.0 | 3 | Tested by us |

- To see which kernel you have: `uname -r`. Nothing extra to install: no ROCm, no Vulkan, no DKMS driver.
- On first start the app checks the GPU driver, its compute interface (`/dev/kfd`) and your access to it, and tells you
  what to change.
- On another distribution or kernel? Tell us how it went, working or not, in a
  [results issue](https://github.com/agentionai/gyro-engine/issues/new?template=results.yml) with your `uname -r`.
  We add it to the table above, marked "Reported by testers".

## Feedback

This is a beta: tell us what breaks, and what works.

- **Problems:** open an [issue](https://github.com/agentionai/gyro-engine/issues/new/choose). In the app,
  **Settings → Advanced → Copy diagnostics** and paste it in. Diagnostics hold versions, the machine check and the last
  error, never your chats.
- **Your results:** we'd love to see them. Post your machine, model and speeds as a
  [results issue](https://github.com/agentionai/gyro-engine/issues/new?template=results.yml), or share them on X.

## Support

The beta is free. If it puts your Strix Halo box to good use, you can
[buy me a coffee](https://buymeacoffee.com/agentionai) or some GPU time. AgentionAI is a one-person team, and it
pays for the testing and benchmarking.

## Built with

[Marshall](https://www.npmjs.com/package/@agentionai/marshall-cli) and
[@agentionai/agents](https://www.npmjs.com/package/@agentionai/agents), Electron and Preact. Every component and its licence is listed in the app under **About → Licences**.

## Licence

The beta is free to use. **Source code isn't published yet:** this repo holds the releases and documentation. The
binary is under the [beta licence](LICENSE.md): free to use and evaluate, no redistribution of the binary, no warranty.
**What is open:** the [Gyro tensor format](https://gitlab.com/agentionai-group/agention-gyro): its byte-level specification, a C and a Python
decoder and a reference encoder, under Apache-2.0. Models keep their own licences, linked from each model's page.

<p align="center"><br><sub>Made by AgentionAI · models run on your machine · no account · <a href="https://buymeacoffee.com/agentionai">buy me a coffee</a></sub></p>
