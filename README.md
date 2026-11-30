<!--
  README of agentionai/gyro-engine (releases now, the code at launch). Open: the app name (working name "Gyro Engine")
  and the licence line.
  Media: media/ is made by `npm run shots` + `npm run readme-art` in the app (agention-gyro-inference/app). The current
  set comes from the demo engine (MOCK DATA badge, invented speeds): re-shoot from the real engine before this repo goes
  public (GYRO_SHOTS_ENGINE, through fwr). Speeds: none on this page until they are in the claims ledger (Belay); copy
  check by Mira.
-->

<p align="center">
  <img src="media/hero.png" alt="Gyro Engine. Turn. Press. Talk. Big open models at full speed on your own machine." width="100%">
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#whats-inside"><b>What's inside</b></a> &nbsp;·&nbsp;
  <a href="#use-it-from-other-apps"><b>Other apps</b></a> &nbsp;·&nbsp;
  <a href="#what-you-need"><b>What you need</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/agentionai/gyro-engine/releases"><b>Releases</b></a>
</p>

<p align="center">
  <img alt="Public beta" src="https://img.shields.io/badge/status-public%20beta-ffb020?style=flat-square&labelColor=111110">
  <img alt="Linux x86_64" src="https://img.shields.io/badge/linux-x86__64-f4efe4?style=flat-square&labelColor=111110">
  <img alt="GPU gfx1151" src="https://img.shields.io/badge/gpu-gfx1151-ff6b2c?style=flat-square&labelColor=111110">
  <img alt="Local only" src="https://img.shields.io/badge/runs-100%25%20local-34d399?style=flat-square&labelColor=111110">
</p>

---

## One dial. Every model.

Spin the outer ring to pick a model, the inner ring to pick how much it reads at once, press the centre. The dial shows
what fits in your memory **before** you download a single byte.

<p align="center">
  <img src="media/dial.webp" alt="The dial: rings spin up, the outer ring picks a model family, the inner ring the context" width="840">
</p>

## Install

```sh
curl -fsSL https://github.com/agentionai/gyro-engine/releases/latest/download/install.sh | sh
```

That's it. One line, **no sudo**, everything inside your home folder. The installer is short and
[readable](https://github.com/agentionai/gyro-engine/releases/latest/download/install.sh):

1. **Checks** the machine: Linux x86_64, a gfx1151 GPU, access to it.
2. **Downloads** the AppImage and verifies its SHA-256 against the release manifest.
3. **Installs** to `~/.local/share/gyro-engine/app`, adds `gyro-engine` to `~/.local/bin` and a menu entry.

It downloads the manifest and the AppImage, and sends nothing about you or your machine.

<table>
<tr><td><b>Update</b></td><td>Run the same line again. The previous version stays, so you can go back.</td></tr>
<tr><td><b>Pin a version</b></td><td><code>curl -fsSL …/install.sh | sh -s -- --version 0.1.0-beta.1</code></td></tr>
<tr><td><b>Uninstall</b></td><td><code>… | sh -s -- --uninstall</code> keeps your models, chats and settings; <code>--purge</code> removes them too.</td></tr>
<tr><td><b>By hand</b></td><td>Download the <code>.AppImage</code> from <a href="https://github.com/agentionai/gyro-engine/releases">Releases</a>, check it against its <code>.sha256</code>, <code>chmod +x</code>, run.</td></tr>
</table>

<p align="center"><img src="media/facts.png" alt="0 bytes of your chats leave the machine. 1 line to install. /v1 OpenAI-compatible API. Several models side by side." width="100%"></p>

## What's inside

### Ask for it. Watch it run.

Ask for a three.js scene, a chart or a React component and it runs **right next to the answer**, in a sandbox with no
network. Python runs offline too, for calculations and plots. Ask for a change and the model rewrites only the lines
that change.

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
<b>A coding agent with brakes.</b> Point it at a folder: it plans, shows a card for every read, edit and command, and
waits for your OK before it changes anything.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="media/tile-monitor.png" alt="Monitor: every token, every watt" width="100%"><br>
<b>Nothing hidden.</b> What's loaded, how fast it writes, memory, package power, temperatures and fans, live. Press
<kbd>a</kbd> for the ambient view on a second screen.
</td>
<td width="50%" valign="top">
<img src="media/tile-apps.png" alt="Other apps: your tools, your engine" width="100%"><br>
<b>Your tools, your engine.</b> An OpenAI-compatible API on this machine. Marshall, pi, editors and your own scripts
use the model you loaded.
</td>
</tr>
</table>

**And more:** long documents (attach a PDF and see how much of the context it takes) · MCP servers and Agent Skills ·
several models loaded side by side · thinking folded away · maths and markdown drawn as they stream.

## Use it from other apps

The engine serves an OpenAI-compatible API at **`http://127.0.0.1:8090/v1`**, on this machine only.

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

## What you need

| | |
|---|---|
| **Machine** | Ryzen AI Max (Strix Halo, gfx1151 GPU). Other GPUs aren't supported yet. |
| **System** | Linux x86_64 with glibc 2.39 or newer (Ubuntu 24.04 or newer, for example) and the amdgpu driver. |
| **GPU access** | Your user in the `render` group: `sudo usermod -aG render $USER`, then log out and in. The app checks this on first start. |
| **Memory** | The dial shows which models fit before you download. The biggest ones need the GPU to address most of the memory: the app explains the two kernel parameters that raise it. Your call. |
| **Disk** | About 8 to 120 GB per model. Parts shared between models download once. |
| **Optional** | FUSE 2 (`libfuse2t64` on Ubuntu) for a faster start. Without it, it still runs. |

## Feedback

This is a beta: tell us what breaks. In the app, **Settings → Advanced → Copy diagnostics** and paste it with what you
were doing. Diagnostics hold versions, the machine check and the last error, never your chats.

## Built with

[Marshall](https://www.npmjs.com/package/@agentionai/marshall-cli) and
[@agentionai/agents](https://www.npmjs.com/package/@agentionai/agents), Electron and Preact. Every component and its
licence is listed in the app under **About → Licences**.

## Licence

To be decided before launch. Models keep their own licences.

<p align="center"><br><sub>Made by agentionai · runs on your machine, stays on your machine</sub></p>
