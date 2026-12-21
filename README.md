**English** · [Türkçe](./README.tr.md)

# Qwen-Image-2512 · Image Studio

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/emrebalkan16/qwen-image-2512-colab-image-studio/blob/main/qwen_image_studio.ipynb)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![Engine Diffusers](https://img.shields.io/badge/Engine-Diffusers-087F8C)
![Weights BF16](https://img.shields.io/badge/Weights-BF16-6750cc)
![Image PNG](https://img.shields.io/badge/Image-PNG-A43421)

Describe an image on your phone and download it as a PNG. The Turkish web interface runs [Qwen-Image-2512](https://huggingface.co/Qwen/Qwen-Image-2512) on your Colab GPU with Diffusers.

<p align="center">
  <img src="./docs/flow-en.svg" width="280" alt="Prompt · ngrok · FastAPI · Qwen-Image-2512 · BF16 · PNG up to 1664 px">
</p>

[![Samples: a carpet weaver, a conference poster, a coffee brand logo, a book cover and the Maiden's Tower at sunset](./docs/sample.jpg)](https://emrebalkan16.github.io/#gorseller)

*[See the gallery](https://emrebalkan16.github.io/#gorseller): 54 images in six series, each rendered from a single English prompt in about 46 s on an RTX PRO 6000 Blackwell. The people and the brand are not real.*

> Do not create images that imitate real people, brands or documents. Label the images as AI-generated. Prompts and images travel through ngrok to your Colab runtime.

## Quick start

1. [Open the notebook](./qwen_image_studio.ipynb) with the Colab badge. Choose an **RTX PRO 6000 Blackwell 96 GB** or **A100 80 GB** runtime. The 20B image transformer and the Qwen2.5-VL text encoder take about 54 GB in BF16, so the notebook requires 62 GiB of free VRAM. On smaller GPUs set `OFFLOAD = True` in step 1, which is much slower.
2. Make sure the runtime has about 65 GB of free disk. The pinned weights are stored in BF16 on Hugging Face (53.7 GiB).
3. Add the following Colab Secrets and grant notebook access.

| Secret | Value |
| --- | --- |
| NGROK_TOKEN | [ngrok authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) |
| IMAGE_PASSWORD | Login password, at least 12 characters |
| IMAGE_USERNAME | Optional login name, defaults to admin |
| IMAGE_API_KEY | Optional for the web app. Set a random key of at least 32 characters for API clients. |
| HF_TOKEN | Optional [Hugging Face token](https://huggingface.co/settings/tokens) for faster downloads |

4. Select **Run all** with STOP disabled. Step 4 downloads the model and prints progress. Step 8 renders a 16:9 test image. Step 9 opens HTTPS and displays a QR code. Keep the runtime connected.
5. Scan the code and sign in. Describe the image, pick an aspect ratio and optionally a seed. The page shows progress and the remaining time. If you reload the page or switch back to the tab, it continues following the job.

Describe subject, setting, light and camera in full sentences, for example "Golden hour on a rooftop terrace in Istanbul, the Galata Tower softly blurred behind two friends, 35mm photograph, shallow depth of field." The model follows English and Chinese prompts best. It renders English text in the image reliably, for example on signs, posters and book covers. Turkish text with letters such as ı, İ, ş and ğ often comes out misspelled.

The studio pairs with the [Wan 2.2 video studio](https://github.com/emrebalkan16/wan-2.2-i2v-colab-video-studio): create a still here, then animate it there. The two models do not fit on one 96 GB GPU together, so stop one studio before starting the other.

## Session controls

Run `studio_status()` for job counters and GPU memory and `logs()` for the server log. To close the tunnel and server and free the GPU, run `stop_studio()` or set `STOP = True` and run only step 11. The weights stay on disk, so steps 7–9 restart the studio without downloading again. Reset STOP before Run all. Clear outputs, including the test image and the QR code, before sharing the notebook.

## API

Copy [.env.example](.env.example) to .env on your computer and set the public URL without a trailing slash and the same API key as in Colab. Install `requests` and `python-dotenv`.

```python
import os, time, requests
from pathlib import Path
from dotenv import load_dotenv

load_dotenv(".env")
base = os.environ["IMAGE_BASE_URL"].rstrip("/")
headers = {"Authorization": "Bearer " + os.environ["IMAGE_API_KEY"],
           "ngrok-skip-browser-warning": "1"}
r = requests.post(base + "/v1/images/generate", headers=headers, timeout=60,
    json={"prompt": "A cozy wooden cabin beside a calm mountain lake at sunrise, photorealistic.",
          "shape": "16:9"})
r.raise_for_status()
job = base + "/v1/jobs/" + r.json()["id"]
while True:
    time.sleep(5)
    r = requests.get(job, headers=headers, timeout=30)
    r.raise_for_status()
    state = r.json()
    if state["state"] == "error":
        raise RuntimeError(state["message"])
    if state["state"] == "done":
        break
    print(state["state"], state.get("step", 0), "/", state["steps"])
r = requests.get(job, headers=headers, params={"download": "true"}, timeout=60)
r.raise_for_status()
Path("output.png").write_bytes(r.content)
```

Optional fields: `seed` (0–2147483647) repeats a result. `DELETE /v1/jobs/{id}` cancels a queued or running job. Authenticated clients can read `GET /v1/stats`.

## Limits and troubleshooting

- Prompt: 1–2000 characters.
- Output: PNG at the official Qwen-Image-2512 sizes. `shape` is `16:9` (1664×928, default), `9:16` (928×1664), `1:1` (1328×1328), `4:3` (1472×1104), `3:4` (1104×1472), `3:2` (1584×1056) or `2:3` (1056×1584). 50 steps, true CFG 4.0 and the official negative prompt are used.
- Measured on an RTX PRO 6000 Blackwell (96 GB): 46 s for a 16:9 image (about 0.9 s per step) and 46–51 s for the other shapes.
- One GPU worker renders one image at a time. Up to 4 jobs can be active or queued, and each browser session or API key can have one. Retry after completion if you receive HTTP 429.
- Finished images can be downloaded for 30 minutes. The last 8 results are kept in memory. Browser sessions last 6 hours.
- If startup fails, read `logs()`. Check free VRAM and disk in step 2. The model and libraries are pinned: Diffusers 0.43.0, Transformers 5.27.1 and PyTorch 2.11.0 with CUDA 12.8.

The model is licensed under Apache 2.0 by the Qwen team.
