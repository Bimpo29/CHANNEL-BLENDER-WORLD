# START_HERE.md

## What this project is
Blender World Builder — a reusable pipeline for making short 3D-looking story videos (9:16 vertical, 1080x1920, 30 fps, 30-50 seconds) with Blender, rendered on Kaggle GPU. The end result is a complete skill and template that another OpenCode on another computer can continue from without prior knowledge.

## What to install
- Python 3.12+
- Kaggle CLI: `pip install kaggle`
- FFmpeg (for local video analysis and joining frames): install via winget or download from gyan.dev
- Git
- Blender (local, optional — renders happen on Kaggle GPU)

## Kaggle token
- Token is at `C:\Users\runneradmin\.kaggle\access_token` (KGAT_ format)
- Copy is at `BlenderWorld/secrets/KAGGLE_API_TOKEN.txt`
- To use: `set KAGGLE_API_TOKEN=KGAT_5a237192d7f4c6ca382027e8ffd84075` (Windows) or export it (Linux/Mac)

## Smoke test
1. Open a fresh PowerShell/CMD shell
2. Run: `kaggle --version` (should print Kaggle CLI version)
3. Run: `ffmpeg -version` (should print FFmpeg version)
4. Run: `python --version` (should print Python 3.12.x)

## How to make a new video from a script and voice
1. Put your voice file in `input/voice/`
2. Write your shot list in `study/shot_tables/`
3. Build Blender scene with Python: `blender -b -P blender/scripts/build_scene.py`
4. Render on Kaggle: `kaggle kernels push -p kaggle/runner` then `kaggle kernels output USER/SLUG -p renders/previews`
5. Join frames with FFmpeg: `ffmpeg -i renders/previews/shot_%04d.jpg -c:v libx264 -crf 18 -pix_fmt yuv420p out/demo/video.mp4`

## Current state and next step
- Phase: 0 (Environment) — done
- Next step: Verify ffmpeg and Kaggle CLI in fresh shell; check Blender availability locally
- Exact next command: `ffmpeg -version && kaggle --version`
- Waiting for owner: yes — on Phase 0 report approval
