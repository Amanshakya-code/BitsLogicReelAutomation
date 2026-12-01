# Optional FFmpeg Reel Renderer

The main BitsLogic pipeline generates animated box-world videos through the companion `tech-shorts` engine. This optional Python utility renders a simple vertical reel from one background image or looping video, an audio track, and optional SRT subtitles.

## Requirements

- Python 3.10 or newer
- FFmpeg installed and available on your PATH

## Run

From the repository root:

```bash
python render_reel.py --background path/to/background.jpg --audio path/to/audio.mp3 --output out/reel.mp4
```

Add subtitles with `--subtitles`:

```bash
python render_reel.py --background path/to/background.mp4 --audio path/to/audio.mp3 --subtitles path/to/captions.srt --output out/reel.mp4
```

The utility scales and center-crops the background to 1080 × 1920, normalizes audio, encodes H.264/AAC, and stops when the audio ends. It creates the output directory if needed. The renderer is independent of the scheduled pipeline and does not publish or upload the resulting MP4.
