# AI Video Editor

A workspace for editing videos with an AI agent (Claude Code). You drop in footage, describe the edit you want, and the agent cuts, captions and animates it using these tools:

| Tool | What it does here |
|---|---|
| [Remotion](https://github.com/remotion-dev/remotion) | Builds videos and motion graphics with React code |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Builds videos with HTML/CSS: captions, titles, overlays, edits over footage |
| [FFmpeg](https://ffmpeg.org) | Cuts, joins, converts, resizes and extracts audio |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Transcribes speech into subtitles (`.srt`) |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Downloads reference videos from YouTube, Instagram, TikTok and more |

> **Videos are not stored in this repo.** GitHub rejects files over 100 MB, so footage, references and exports stay on your computer only. Back them up separately (Google Drive, an external drive, etc.).

---

## Folder layout

```
Ai-video-editor/
├── Raw Footages/   ← put your own clips here
├── References/     ← example videos or images whose style you want
├── Exports/        ← finished videos land here
├── remotion/       ← Remotion project (React)
├── hyperframes/    ← HyperFrames project (HTML)
└── .claude/        ← settings for opening the editors in Claude's browser pane
```

---

## Using it every day

1. **Add your files.** Copy clips into `Raw Footages` and any style examples into `References`. For an online reference, you can just paste its link to Claude.
2. **Open Claude Code in this folder** (the desktop app's Code tab, or run `claude` in a terminal here).
3. **Describe the edit in one message**, for example:
   > Use `interview.mp4` from Raw Footages. Cut the long pauses, add bold word-by-word captions, make it 9:16 for Reels, and match the style of `ref1.mp4` in References.
4. **Watch and tweak.** Claude can open the editors in the browser so you can preview the video while it works. Ask for changes in plain words ("bigger captions", "faster intro").
5. **Collect the result** from the `Exports` folder.

### Opening the visual editors yourself

Remotion Studio (http://localhost:3000):

```powershell
cd remotion; npm run dev
```

HyperFrames Studio (http://localhost:3002):

```powershell
cd hyperframes; npm run dev
```

Press `Ctrl + C` in the terminal to stop either one.

### Handy commands

Download a reference video:

```powershell
yt-dlp -o "References/%(title)s.%(ext)s" "https://www.youtube.com/watch?v=VIDEO_ID"
```

Turn a clip into subtitles (two steps: extract audio, then transcribe):

```powershell
ffmpeg -i "Raw Footages/clip.mp4" -ar 16000 -ac 1 -c:a pcm_s16le clip.wav
```

```powershell
whisper-cli -m C:\Users\ADMIN\Tools\whisper\models\ggml-small.bin -f clip.wav -osrt -of "Exports/clip"
```

Render the projects to MP4:

```powershell
cd remotion; npx remotion render HelloWorld ../Exports/remotion.mp4
```

```powershell
cd hyperframes; npm run render
```

---

## Saving your work to GitHub

After making changes to the projects, run these from the `Ai-video-editor` folder (or just ask Claude to "push to GitHub"):

```powershell
git add -A
```

```powershell
git commit -m "Describe what you changed"
```

```powershell
git push
```

To see what changed before saving: `git status`.

---

## Setting it up on another computer

### 1. Install the tools

You need [Git](https://git-scm.com) and [Node.js 22 or newer](https://nodejs.org). Then:

```powershell
winget install --id Gyan.FFmpeg -e
```

```powershell
winget install --id yt-dlp.yt-dlp -e
```

**whisper.cpp:** download `whisper-blas-bin-x64.zip` (or a `cuda` build if you have an NVIDIA card) from the [releases page](https://github.com/ggml-org/whisper.cpp/releases), unzip it to `C:\Users\<you>\Tools\whisper`, and add its `Release` folder to your PATH. Then download a speech model, e.g. [`ggml-small.bin`](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small.bin), into `C:\Users\<you>\Tools\whisper\models`.

**yt-dlp + YouTube:** YouTube needs a JavaScript runtime. Tell yt-dlp to use Node by creating `%APPDATA%\yt-dlp\config.txt` containing:

```
--js-runtimes node
```

**HyperFrames CLI:**

```powershell
npm install -g hyperframes
```

### 2. Get the code

```powershell
git clone https://github.com/Akshit-Ramola/Ai-video-editor.git
```

```powershell
cd Ai-video-editor
```

### 3. Install project packages

```powershell
cd remotion; npm install; cd ..
```

The HyperFrames project needs no install step.

### 4. Recreate the media folders' contents

`Raw Footages`, `References` and `Exports` come down empty. Copy your videos back in from your backup.

### 5. Check everything works

```powershell
ffmpeg -version
```

```powershell
yt-dlp --version
```

```powershell
whisper-cli --help
```

```powershell
cd remotion; npx remotion compositions
```

The first Remotion run downloads a headless browser (~130 MB), so give it a minute.

---

## Notes

- **No NVIDIA GPU?** Everything still works on the CPU; transcription and rendering are just slower. For better transcripts, swap `ggml-small.bin` for `ggml-medium.bin`.
- **Remotion license:** free for individuals and teams of up to 3. Companies above that need a [paid license](https://www.remotion.dev/docs/license/pricing).
- **HyperFrames Studio app:** a separate desktop app with a free plan is available at [hyperframes.studio](https://hyperframes.studio/studio/download). Not required for this repo.
