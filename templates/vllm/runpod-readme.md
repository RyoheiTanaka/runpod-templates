## vLLM + SSH tunnel (Qwen3-8B by default)

An OpenAI-compatible vLLM 0.34.0 API on a Pod, reached from your own machine through an SSH tunnel. Built for local coding agents such as OpenCode. The API listens on `127.0.0.1:8000` inside the Pod only; it is never exposed on a public proxy URL.

Verified on an **A40 with host CUDA 13.2** (Qwen/Qwen3-8B, SSH forwarding, authenticated chat, tool calling). The template allows host CUDA 13.2 only, the version it was verified on.

### Before you deploy

1. Register your **SSH public key** in RunPod settings. It is injected as `PUBLIC_KEY`. Never provide a private key.
2. Set **`VLLM_API_KEY`** to your own secret. The placeholder `your-vllm-api-key` is rejected and the Pod stops at startup.
3. Keep the container start command empty. The image's entrypoint sets up SSH and starts vLLM.
4. Storage: Container Disk 30 GB, Volume Disk 0 GB by default. The model is downloaded again after every stop. Add a Volume Disk (for example 50 GB) only if you want the model cache kept; it bills while the Pod is stopped.

### Connect

Copy the Pod's **SSH over exposed TCP** command and add the tunnel:

```
ssh root@<pod-ip> -p <ssh-port> -i <your-key> -L 8000:localhost:8000
```

Keep it open. The `ssh.runpod.io` proxy command does not support forwarding. SSH comes up before the model finishes loading; wait until `/health` answers 200:

```
curl http://localhost:8000/health
curl http://localhost:8000/v1/models -H "Authorization: Bearer <your VLLM_API_KEY>"
```

Use `http://localhost:8000/v1` as the base URL and `Qwen/Qwen3-8B` as the model name in your client.

### Environment variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `MODEL_ID` | `Qwen/Qwen3-8B` | Hugging Face repository ID or a local path |
| `MAX_MODEL_LEN` | `32768` | Context length; must fit the model and GPU |
| `GPU_MEMORY_UTILIZATION` | `0.95` | vLLM GPU memory fraction |
| `ENABLE_AUTO_TOOL_CHOICE` | `true` | Tool calling for coding agents |
| `TOOL_CALL_PARSER` | `hermes` | Parser for Qwen3; other models may need another parser |
| `ENFORCE_EAGER` | `true` | Verified preset |
| `VLLM_API_KEY` | required | Your API key |
| `HF_TOKEN` | unset | Only for gated models; the placeholder is ignored |
| `VLLM_EXTRA_ARGS_JSON` | `[]` | Extra vLLM arguments as a JSON array |

Other models are not verified. vLLM must support the architecture, and the GPU memory and disk must be large enough.

### When you are done

Closing SSH does not stop billing. Stop or terminate the Pod in the console.

Source, Dockerfile and a step-by-step OpenCode guide (Japanese): https://github.com/RyoheiTanaka/runpod-templates/tree/main/templates/vllm
