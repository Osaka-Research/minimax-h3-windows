# MiniMax H3 (Hailuo 3.0) for Windows

**Self-hosted Windows worker that runs MiniMax H3 text-to-video generation locally on a single 12GB+ NVIDIA GPU via ComfyUI — with one-command setup, zero manual workflow exports, and self-healing background execution.**

[![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white)](https://github.com/Osaka-Research/minimax-h3-windows)
[![GPU: NVIDIA CUDA 12GB+](https://img.shields.io/badge/NVIDIA%20CUDA-12GB%2B%20VRAM-76B900?logo=nvidia&logoColor=white)](https://huggingface.co/Comfy-Org/MiniMax-H3)
[![GitHub last commit](https://img.shields.io/github/last-commit/Osaka-Research/minimax-h3-windows)](https://github.com/Osaka-Research/minimax-h3-windows/commits/main)
[![GitHub stars](https://img.shields.io/github/stars/Osaka-Research/minimax-h3-windows?style=social)](https://github.com/Osaka-Research/minimax-h3-windows)

[Quick Start](#quick-start) · [Why This Exists](#why-this-exists) · [Features](#features) · [How It Works](#how-it-works) · [Configuration](#configuration) · [Troubleshooting](#known-issues-and-troubleshooting)

```mermaid
flowchart LR
    User["Remote Device / Browser"] -->|"Submit prompt"| Server["minimax-h3-server (Remote Queue)"]
    Server -->|"GET /jobs/next (X-Worker-Id)"| Worker["pipeline.py (Windows Worker)"]
    Worker -->|"ensure_running() + POST /prompt"| Comfy["Local ComfyUI (127.0.0.1:8188)"]
    Comfy -->|"INT8 + NVFP4 offload on CUDA"| GPU["Single NVIDIA GPU (12GB+)"]
    GPU -->|"MP4 video output"| Worker
    Worker -->|"POST /jobs/{id}/result"| Server
    Watchdog["Windows Task Scheduler (15-min watchdog)"] -.->|"Auto-start & recover"| Worker
```

---

## Why This Exists

MiniMax's official BF16 H3 weights weigh ~118 GB and target 4-GPU production setups, while running ComfyUI manually requires clicking through browser UI templates and exporting API JSON by hand. This repository automates the entire single-GPU Windows setup using `Comfy-Org/MiniMax-H3` quantized checkpoints (~42.5 GB total) and runs an unattended fetch-generate-upload loop paired with [`minimax-h3-server`](https://github.com/Osaka-Research/minimax-h3-server).

| Capability | Official MiniMax Docs | Manual ComfyUI Setup | `minimax-h3-windows` |
| :--- | :--- | :--- | :--- |
| **Target Hardware** | 4 GPUs (BF16, ~118 GB) | Single NVIDIA GPU (quantized) | **Single 12GB+ NVIDIA GPU** (~42.5 GB) |
| **Prerequisites** | Manual Python / CUDA setup | Manual Git, Python, PyTorch, weights | **One-command PowerShell bootstrap** |
| **Workflow Export** | Custom inference scripts | Manual browser *"Export (API Format)"* | **Automated subgraph flattener** (`setup_workflow.py`) |
| **Crash Recovery** | DIY process supervision | Stops if ComfyUI or terminal closes | **Self-healing loop + 15-min Windows watchdog** |
| **Multi-GPU Scaling** | Static deployment | Manual per-machine queuing | **Drop-in multi-PC polling** (`X-Worker-Id`) |

---

## Features

- **Zero-Dependency One-Command Install:** `bootstrap.ps1` sets a process-scoped execution policy, finds a drive with 80 GB+ free space, and installs `winget`, Python 3.13, Git, VC++ Redistributable, CUDA PyTorch (`cu130`), ComfyUI, and quantized H3 weights automatically.
- **Single-GPU Quantized Footprint (~42.5 GB):** Pulls Comfy-Org's pruned INT8 diffusion model (~21 GB), NVFP4 Qwen3-VL text encoder (~15.7 GB), and FP16/FP32 video/audio VAEs (~5.8 GB) instead of the ~118 GB BF16 weights.
- **No Browser Workflow Export:** `setup_workflow.py` fetches the official `Comfy-Org/workflow_templates` JSON, queries your live ComfyUI `/object_info` schema, flattens nested H3 subgraphs in `workflow_convert.py`, and auto-populates `prompt_node_id` and `prompt_input_key` in `config.json`.
- **Self-Healing Background Service:** Registers `MiniMaxH3Pipeline` in Windows Task Scheduler (user logon trigger + 5x restart-on-failure + 15-minute `IgnoreNew` watchdog) and calls `ensure_running()` before every job.
- **Multi-Machine Horizontal Scaling:** Run on multiple Windows PCs pointing at the same `minimax-h3-server` instance; each worker identifies itself via `X-Worker-Id` and only polls when idle.
- **Local Dry-Run CLI:** Test generation locally with `python pipeline.py --prompt "..."` (writes `outputs/local-test.mp4` without polling or uploading).

---

## Quick Start

> **Prerequisite:** A Windows machine with an **NVIDIA GPU and up-to-date driver** plus ~60–80 GB of free disk space. Everything else (Python, Git, CUDA PyTorch, ComfyUI, model weights) is installed automatically.

### 1. Install on Windows

Open PowerShell on your GPU machine and run:

```powershell
irm https://raw.githubusercontent.com/Osaka-Research/minimax-h3-windows/main/bootstrap.ps1 | iex
```

*(As with any `irm | iex` command, inspect [`bootstrap.ps1`](bootstrap.ps1) and [`install.ps1`](install.ps1) first. Installation prompts for UAC elevation once up front so it can register the auto-start Scheduled Task.)*

<details>
<summary>Manual clone / install options (e.g. skip auto-start)</summary>

```powershell
git clone https://github.com/Osaka-Research/minimax-h3-windows.git
cd minimax-h3-windows
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
.\install.ps1 -SkipAutostart
```

</details>

### 2. Verify Locally Before Unattended Use

Run a single local test prompt to confirm ComfyUI starts, CUDA is active, and video output renders cleanly:

```powershell
.venv\Scripts\activate
python pipeline.py --prompt "a corgi surfing at sunset"
```

Expected output: ComfyUI starts on `127.0.0.1:8188`, generates the clip, and saves `outputs/local-test.mp4` without uploading to the remote queue.

### 3. Run & Monitor the Worker

`install.ps1` starts the background task immediately unless `-SkipAutostart` was passed. Manage or run it manually anytime:

```powershell
# Interactive polling loop (or pass --once for a single job cycle)
.\run.bat

# Check Scheduled Task status and tail live logs
Get-ScheduledTask -TaskName MiniMaxH3Pipeline | Get-ScheduledTaskInfo
Get-Content .\logs\pipeline.log -Tail 50 -Wait

# Remove auto-start Scheduled Task
.\uninstall-autostart.ps1
```

---

## How It Works

### Automated UI-to-API Workflow Conversion

ComfyUI's official MiniMax H3 templates in [`Comfy-Org/workflow_templates`](https://github.com/Comfy-Org/workflow_templates) are published in browser UI format with H3 wrapped inside a nested **subgraph**. Because ComfyUI has no server-side API-export endpoint, [`setup_workflow.py`](setup_workflow.py) and [`workflow_convert.py`](workflow_convert.py) automate conversion on setup:

1. Downloads `video_minimax_h3_t2v.json` and applies any aspect ratio, megapixel, or duration overrides from `config.json`.
2. Starts ComfyUI temporarily and queries `GET /object_info` for exact live node input schemas.
3. Flattens the graph (`WorkflowFlattener`), inlining subgraph boundary sockets and `widgets_values` while skipping non-executing notes (`Note`, `MarkdownNote`).
4. Locates the `prompt` string input (`find_prompt_nodes`), writes `workflow_api.json` + `workflow_source.json`, and saves `prompt_node_id` and `prompt_input_key` to `config.json`.

Re-run `.venv\Scripts\python setup_workflow.py` anytime after updating ComfyUI or changing video dimensions/duration in `config.json`.

### Self-Healing & Failure Handling

- **Transient Network / Server Errors:** `_request_with_retry` retries network exceptions and HTTP 5xx responses up to 3 times with a 5-second backoff (4xx errors fail immediately).
- **Per-Job Isolation:** Job exceptions are caught in `run_once()`, reported to `POST /jobs/{job_id}/fail`, and never crash the worker loop.
- **ComfyUI Watchdog:** `ensure_running()` probes `GET /system_stats` before every job and relaunches ComfyUI (`127.0.0.1:8188`) if it exited. Startup retries 3 times with a 30-second pause.
- **OS-Level Watchdog:** Scheduled Task `MiniMaxH3Pipeline` runs `run-background.bat` hidden at logon, retries up to 5 times at 1-minute intervals on failure, and fires every 15 minutes with `MultipleInstances: IgnoreNew` to recover from hard crashes.

### Project Files

| File | Purpose |
| :--- | :--- |
| [`bootstrap.ps1`](bootstrap.ps1) | One-command installer entry point; picks drive with 80 GB+ free space, clones/unzips repo, runs `install.ps1` |
| [`install.ps1`](install.ps1) | Idempotent setup: `winget`, Python 3.13, Git, VC++ Redist, ComfyUI, CUDA PyTorch (`cu130`), ~42.5 GB weights, workflow & task |
| [`pipeline.py`](pipeline.py) | Main worker loop: polls remote UI, checks ComfyUI health, injects prompt, downloads `.mp4`, uploads result |
| [`comfy_client.py`](comfy_client.py) | ComfyUI subprocess launcher and HTTP API client (`/system_stats`, `/object_info`, `/prompt`, `/history`, `/view`) |
| [`setup_workflow.py`](setup_workflow.py) | Downloads official H3 template, applies config overrides, runs flattener, patches `config.json` |
| [`workflow_convert.py`](workflow_convert.py) | UI-graph to API-graph flattener with subgraph boundary resolution and widget/socket mapping |
| [`config.example.json`](config.example.json) | Default worker, ComfyUI, and video override configuration copied to `config.json` on install |
| [`run.bat`](run.bat) / [`run-background.bat`](run-background.bat) | Interactive launcher and background launcher (logs to `logs\pipeline.log`) |
| [`uninstall-autostart.ps1`](uninstall-autostart.ps1) | Unregisters the `MiniMaxH3Pipeline` Windows Scheduled Task |

---

## Configuration

`install.ps1` copies [`config.example.json`](config.example.json) to `config.json`. By default it points to the hosted [`minimax-h3-server`](https://github.com/Osaka-Research/minimax-h3-server) instance with no auth keys required.

| Key | Default | Description |
| :--- | :--- | :--- |
| `remote_ui_base_url` | `"https://minimax-h3-server.onrender.com"` | Base URL of your `minimax-h3-server` instance |
| `worker_id` | `null` | Identifier sent in `X-Worker-Id` header (defaults to machine hostname) |
| `fetch_prompt_endpoint` | `"/jobs/next"` | `GET` endpoint returning `200 {"job_id", "prompt"}` or `204` |
| `upload_endpoint` | `"/jobs/{job_id}/result"` | `POST` multipart upload endpoint (`video` field, `video/mp4`) |
| `fail_endpoint` | `"/jobs/{job_id}/fail"` | `POST` JSON `{"error": "..."}` endpoint on job failure |
| `poll_interval_seconds` | `10` | Seconds to wait between polls when queue is empty |
| `output_dir` | `"outputs"` | Local folder where generated `.mp4` files are saved |
| `comfyui_dir` | `"ComfyUI"` | Path to the cloned ComfyUI directory |
| `comfyui_host` | `"127.0.0.1"` | Host ComfyUI listens on |
| `comfyui_port` | `8188` | Port ComfyUI listens on |
| `comfyui_extra_args` | `["--lowvram"]` | Extra CLI flags passed to `ComfyUI/main.py` |
| `workflow_template` | `"t2v"` | Official H3 template key (`t2v`, `i2v`, or `r2v` in `setup_workflow.py`) |
| `workflow_path` | `"workflow_api.json"` | Generated API-format workflow file submitted to ComfyUI |
| `prompt_node_id` | `null` | Auto-filled by `setup_workflow.py` |
| `prompt_input_key` | `null` | Auto-filled by `setup_workflow.py` |
| `video_aspect_ratio` | `null` | Optional `ResolutionSelector` preset (e.g. `"9:16 (Portrait Widescreen)"`; `null` = `16:9`) |
| `video_megapixels` | `null` | Optional megapixel budget passed to `ResolutionSelector` (`null` = `0.4`) |
| `video_duration_seconds` | `null` | Optional video duration in seconds (`null` = `5`) |

<details>
<summary>Supported <code>video_aspect_ratio</code> presets and CLI flags</summary>

**`video_aspect_ratio` presets:**
- `"1:1 (Square)"`
- `"2:3 (Portrait Photo)"` / `"3:2 (Photo)"`
- `"3:4 (Portrait Standard)"` / `"4:3 (Standard)"`
- `"9:16 (Portrait Widescreen)"` / `"16:9 (Widescreen)"`
- `"21:9 (Ultrawide)"`

*(Re-run `.venv\Scripts\python setup_workflow.py` after changing `video_aspect_ratio`, `video_megapixels`, or `video_duration_seconds`.)*

**`pipeline.py` CLI flags:**

| Flag | Behavior |
| :--- | :--- |
| *(none)* | Runs continuous poll-generate-upload loop |
| `--once` | Polls once, runs one job if queued, and exits |
| `--prompt "..."` | Skips remote server; generates locally to `outputs/local-test.mp4` |

</details>

---

## Known Issues and Troubleshooting

- **Hardware Verification Status:** `workflow_convert.py` was verified against the live downloaded `video_minimax_h3_t2v.json` template, and `install.ps1` / `bootstrap.ps1` were built against official Windows, `winget`, PyTorch, and ComfyUI documentation — they have **not** yet been run end-to-end on a physical Windows GPU machine. Run `python pipeline.py --prompt "test"` manually once before relying on unattended execution.
- **12GB VRAM Requirement:** Based on ComfyUI's own documentation for [`Comfy-Org/MiniMax-H3`](https://huggingface.co/Comfy-Org/MiniMax-H3). If generation hits CUDA OOM, try adding `--novram` or `--cpu` to `comfyui_extra_args` in `config.json`, or switching the diffusion checkpoint to `pruned_fp8_scaled`.
- **Missing Visual C++ DLL Errors:** `install.ps1` attempts silent installation of `Microsoft.VCRedist.2015+.x64` via `winget`. If ComfyUI fails to launch with a DLL error, install it directly from [aka.ms/vs/17/release/vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- **Output Key Order in `/history`:** `comfy_client.py` inspects `videos`, `gifs`, and `images` in order when extracting the generated file from ComfyUI's `/history` response.
- **Headless / Logged-Out Operation:** The default Scheduled Task triggers at user logon without requiring stored credentials. True logged-out execution requires registering the task with `-RunLevel Highest` and stored credentials.

---

If this saved you setup time, consider giving the repo a star so other single-GPU Windows builders can find it.
