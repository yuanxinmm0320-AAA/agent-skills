---
name: video-post-production-tools
description: Post-production tools for the Kaggle H3 video pipeline: re-sync lip movement with MuseTalk when a swapped narration loses lip sync, generate one original score per episode with ACE-Step, smooth segment seams with RIFE frame interpolation, upscale 480p segments with Real-ESRGAN anime models, and build subtitles from WhisperX with pysubs2. Use whenever a finished H3 segment needs fixing after generation, or a new episode needs music, smoother cuts, sharper picture, or subtitles. Runs on Kaggle T4 or the Mac. Complements kaggle_h3_video_generation, which covers generation itself — read that skill for session setup, quota checks, and the stitch/mix rules.
---

# Video Post-Production Tools

These five tools fix things after generation. Generation itself lives in `kaggle_h3_video_generation` — do not repeat it here, read that skill for session setup, quota checks, and the stitch/mix rules.

## Shared rules

- Kaggle sessions are ephemeral: reinstall each tool in a fresh GPU session, run one GPU session at a time, check the weekly GPU quota first, and stop the session as soon as the work is done.
- Test each tool on one 10-second segment before you run a whole episode through it.
- Verify outputs the same way the H3 skill verifies dialogue: WhisperX confirms words and timing, and the user is the final ear for lip sync and the final eye for picture quality.

## 1. MuseTalk — re-sync lip movement

Use it when a narration swap loses lip sync (Edge TTS replacing an H3 line) or when an H3 segment's mouth does not match its line. It repaints only the 256x256 face region from the new audio, so head pose and expression stay exactly as generated. It supports Chinese audio. Use version 1.5.

- License: MIT. Repo: https://github.com/TMElyralab/MuseTalk

### Install (Kaggle GPU session)

```bash
git clone https://github.com/TMElyralab/MuseTalk.git
cd MuseTalk
pip install torch==2.0.1 torchvision==0.15.2 torchaudio==2.0.2 --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
pip install --no-cache-dir -U openmim
mim install mmengine
mim install "mmcv==2.0.1"
mim install "mmdet==3.1.0"
mim install "mmpose==1.1.0"
```

The README pins torch 2.0.1 and CUDA 11.8. If the Kaggle image already carries a newer torch that works, try without the downgrade first and pin only if the install fails.

### Weights

```bash
sh ./download_weights.sh
```

This pulls the weights from Hugging Face into `./models/`: the MuseTalk 1.5 UNet, sd-vae-ft-mse, whisper-tiny, dwpose, syncnet, face-parse-bisent, and resnet18.

### Run

Set `video_path` and `audio_path` in `configs/inference/test.yaml`, then run:

```bash
sh inference.sh v1.5 normal
```

The explicit form of the same call (ffmpeg must be on PATH, or set `FFMPEG_PATH` as the README describes):

```bash
python -m scripts.inference --inference_config configs/inference/test.yaml --result_dir results/test --unet_model_path models/musetalkV15/unet.pth --unet_config models/musetalkV15/musetalk.json --version v15
```

### Fit to this pipeline

- Feed it the finished segment video plus the new audio (for example the Edge TTS line). Replace the segment with the output, then re-check the line with WhisperX.
- The README recommends 25fps input; segments are 24fps, so convert first and confirm the length is still 10.125 seconds: `ffmpeg -i seg18.mp4 -r 25 seg18_25fps.mp4`.
- It only repaints the mouth region, so it works on close-ups. A wide shot with a small face will not lip-sync well — in that case regenerate the segment instead.
- The README gives no inference VRAM number (only 30fps+ on a V100). It is confirmed to run on a T4 16GB; run one segment first and watch for out-of-memory errors before committing to a batch.

## 2. ACE-Step — one original score per episode

Use it when a new episode needs music that has never been used and hunting Openverse for a fresh track is getting hard. It generates up to 4 minutes per pass, in 19 languages including Chinese, instrumental or with vocals, from style tags plus optional lyrics with `[verse]` / `[chorus]` structure tags.

- License: Apache 2.0. Repo: https://github.com/ace-step/ACE-Step

### Install (Kaggle GPU session)

```bash
git clone https://github.com/ace-step/ACE-Step.git
cd ACE-Step
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu126
pip install -e .
```

Models auto-download to `~/.cache/ace-step/checkpoints` on first run, or pass `--checkpoint_path` to choose a location.

### Run (Gradio, verified)

```bash
acestep --torch_compile true --cpu_offload true --overlapped_decode true
```

Those three flags are the README's recommended launch for the memory-optimized build, which caps VRAM at 8GB — a T4 16GB fits comfortably. The official speed table lists RTX 4090, A100, RTX 3090 (12.76x realtime) and MacBook M2 Max (2.27x) but no T4; expect slower than the 3090 number and still much faster than realtime, and measure on the first run.

### Fit to this pipeline

- Describe the score with tags (for example "cinematic piano, gentle, warm, Chinese classical") and leave lyrics empty for an instrumental track. Set the audio duration to the episode length; one generation covers up to about 4 minutes, so loop with acrossfade the same way Openverse tracks are looped when the episode runs longer.
- The Gradio UI binds port 7865. That works on the Mac and locally, but a Kaggle notebook cell cannot expose that port, so on Kaggle call the library directly: `ACEStepPipeline` from `acestep/pipeline_ace_step.py`, with `checkpoint_dir`, `dtype="bfloat16"`, `torch_compile`, `cpu_offload`, and `overlapped_decode`, passing `audio_duration`, `prompt`, `lyrics`, `infer_step`, and the remaining parameters exactly as `infer.py` in the repo does. The README documents no headless one-shot command, and `infer.py` samples its parameters randomly, so never run `infer.py` as-is — read the default values from `acestep/data_sampler.py` first.
- On the Mac, use `--bf16 false` to avoid errors (README). The official table lists a MacBook M2 Max at 2.27x realtime; the M1 runs the same code path more slowly. Generate on the Mac when Kaggle GPU quota is tight.
- Treat a generated track exactly like an Openverse track: feed it into `music_duck.py`, keep the rule that no track is ever reused (each episode gets a fresh generation), and note that the track is AI-generated — no CC attribution line applies, but disclose the AI involvement.

## 3. RIFE — smooth the seams

Use it when a cut between two segments feels jumpy, a segment's motion stutters, or a transition needs a bridge. It interpolates intermediate frames between two frames. The authors note the 4.22.lite model suits post-processing diffusion-generated video, and the v4.7–4.10 models are optimized for anime scenes.

- License: MIT. Repo: https://github.com/hzwer/ECCV2022-RIFE

### Install (Kaggle GPU session)

```bash
git clone https://github.com/hzwer/ECCV2022-RIFE.git
cd ECCV2022-RIFE
pip3 install -r requirements.txt
```

Download the pretrained HD models from the Google Drive link in the README and unzip them into `train_log/`. On Kaggle, fetch the Drive file with `gdown`. If the main repo's download links go stale, check Practical-RIFE, the maintained fork the README points to.

### Run

```bash
python3 inference_video.py --exp=1 --video=video.mp4
```

`--exp=1` doubles the frame rate (24fps becomes 48fps) and writes `video_2X_xxfps.mp4`; `--exp=2` quadruples it. `--scale=0.5` lowers the processing resolution for high-resolution input.

### Fit to this pipeline

- Seam bridge: take the last 0.5 seconds of segment N and the first 0.5 seconds of segment N+1, join them into one clip, interpolate it at 2x, and use the interpolated middle frames as the transition.
- Whole-film smoothing: interpolate the stitched cut from 24fps to 48fps only if the whole film is delivered at 48fps; otherwise use RIFE on seams and stuttering segments only, so the delivery stays at 24fps.
- The README says audio is removed in slomo mode (`--fps=60`). Re-mux the original audio with ffmpeg after any RIFE pass and verify the length is unchanged.
- The README states no VRAM number; the model is small and 2x 720p interpolation runs at 30fps+ on a 2080Ti, so a T4 has ample headroom. Test on one segment first.

## 4. Real-ESRGAN — upscale 480p to 1080p

Use it when a character looks unclear after the lanczos upscale in the stitch, or when a first frame or still needs sharpening. The AnimeVideo-v3 model is a small model made for animation video, and RealESRGAN_x4plus_anime_6B is the anime image model.

- License: BSD-3-Clause. Repo: https://github.com/xinntao/Real-ESRGAN

### Install (Kaggle GPU session)

```bash
git clone https://github.com/xinntao/Real-ESRGAN.git
cd Real-ESRGAN
pip install basicsr facexlib gfpgan
pip install -r requirements.txt
python setup.py develop
```

### Models

Anime image model (download URL verified from the README):

```bash
wget https://github.com/xinntao/Real-ESRGAN/releases/download/v0.2.2.4/RealESRGAN_x4plus_anime_6B.pth -P weights
```

Take the AnimeVideo-v3 weights from the "anime video models" doc / Model Zoo linked in the README. No direct URL for them was captured — do not guess one.

### Run (frames, verified commands)

```bash
ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0 segXX.mp4
ffmpeg -i segXX.mp4 -vf fps=24 frames/%04d.png
python inference_realesrgan.py -n RealESRGAN_x4plus_anime_6B -i frames --outscale 2.25
ffmpeg -framerate 24 -i results/%04d_out.png -i segXX.mp4 -map 0:v -map 1:a -c:v libx264 -pix_fmt yuv420p -c:a copy segXX_x2.mp4
```

Set `--outscale` to 1080 divided by the segment width (2.25 for a 480-wide segment) — confirm the width with ffprobe first, since the factor follows the actual pixels, not the label "480p". The repo also ships `inference_realesrgan_video.py`, but its flags are not in the README, so use the frame route above or run it with `--help` first.

### Fit to this pipeline

- A full 5-minute film is about 7290 frames, so upscaling everything is slow. Compare one key frame, lanczos versus Real-ESRGAN, side by side first. Only upscale the whole film — or just the segments where characters look unclear — when the difference is visible.
- If VRAM runs short, the Python script takes a `-t` tile option to cap memory. The README states no VRAM number; AnimeVideo-v3 is a small model and a T4 fits it — test one frame first.
- Mac route: the portable ncnn build (`Real-ESRGAN-ncnn-vulkan`) needs no CUDA or PyTorch, and the README lists a macOS executable. It takes images, so extract frames first, and it does not support `--outscale`:
  ```bash
  ./realesrgan-ncnn-vulkan -i input.jpg -o output.png -n realesr-animevideov3 -s 2
  ```
  Then scale the result to 1080x1920 with ffmpeg.

## 5. pysubs2 — subtitles from WhisperX

Use it when subtitles are needed (as an SRT sidecar or burned in), and whenever an audio shift moves the lines — for example segment 18's narration shifting 2.5 seconds — so the subtitles shift with it. It is pure Python with zero dependencies, so it runs on any machine, including the Mac and Kaggle.

- License: MIT. Repo: https://github.com/tkarabela/pysubs2

### Install

```bash
pip install pysubs2
```

### WhisperX JSON to SRT

WhisperX writes segments with `start`, `end`, and `text` in seconds. Build the SRT from them:

```python
import json, pysubs2

data = json.load(open("seg18_whisperx.json"))
subs = pysubs2.SSAFile()
for seg in data["segments"]:
    subs.events.append(pysubs2.SSAEvent(
        start=pysubs2.make_time(s=seg["start"]),
        end=pysubs2.make_time(s=seg["end"]),
        text=seg["text"].strip()))
subs.save("seg18.srt")
```

Test this on one segment first: the load/shift/save calls below are from the README, while the SSAFile construction follows the library's public API.

### Shift, convert, burn in

Shift every line by the same amount the audio moved (verified from the README):

```bash
pysubs2 --shift 2.5s seg18.srt
```

Or in Python:

```python
subs = pysubs2.load("seg18.srt", encoding="utf-8")
subs.shift(s=2.5)
subs.save("seg18_shifted.srt")
```

Convert between formats with `pysubs2 --to srt *.ass`. To burn subtitles into the video, use ffmpeg's subtitles filter — it needs a CJK font, the same Noto Sans SC already downloaded for the "次日" title card in the final cut.

## Already in use — quick reference

These are already part of the pipeline; one line each, no detail here.

- **faster-whisper** (MIT): CTranslate2-accelerated Whisper, about 4x faster with word-level timestamps; already used on Kaggle for the segment 09 line dedup.
- **WhisperX** (BSD-2-Clause): word-level alignment plus speaker diarization on top of faster-whisper; verifies every dialogue line sits inside its own 10-second window. Kaggle install is in `kaggle_h3_video_generation` (pin transformers to 4.46.3, restart the kernel, tiny model with float16).
- **FFmpeg** (LGPL): stitch, mix, duck, extract frames, burn subtitles — the backbone of the whole pipeline. The mix rules are in `kaggle_h3_video_generation`.
- **CosyVoice** (Apache 2.0): 0.5B small model, Chinese TTS with zero-shot voice cloning; candidate in the Qwen3-TTS comparison test.

## Not in this skill

- **ComfyUI**: the user vetoed the ComfyUI H3 workflow twice. Never propose it, and never route any tool above through it.
- **Wan2.2**: parked by the user ("先不跑、留着"). Do not add it here.
- **Fish Speech, MMAudio**: left out on license grounds — Fish Speech's commercial terms are unclear, and MMAudio's weights are CC-BY-NC (non-commercial).

## Verify before you deliver

- Run one segment through any new tool before a whole episode, and check the output file exists with ffprobe (length, resolution, frame rate, audio present).
- After a MuseTalk pass, re-transcribe with WhisperX and ask the user to confirm the mouth matches the line — transcription cannot judge lip sync.
- After an ACE-Step generation, listen to the track once through and confirm it fits the episode's mood before it goes into the mix.
- After RIFE or Real-ESRGAN, compare frames side by side with the untreated version and confirm the change is an improvement, not a new artifact.
