# 7. Free-tool pipeline

A free-first path from idea to posted episode. Tool names are examples; swap in whatever you have. Always check each tool's license and commercial-use terms before publishing.

## Pipeline

| Step | What happens | Free or low-cost options |
|---|---|---|
| 1. Script | Beat sheet, then rubric grading | Any text editor; a free AI chat for brainstorming **generic** structure only |
| 2. Timing pass | Micro-acting and seconds counted | Text editor, timer |
| 3. References | Character sheets, master set | Free tiers of image generators |
| 4. Generation | Short clips of 15–20 seconds | Free tiers of video generators, or open models on a free GPU notebook service |
| 5. Voice | Locked voices, dialogue audio | Free text-to-speech with permitted voices |
| 6. Lip sync | Match mouths to dialogue | Open-source lip-sync models (check licenses of code and model weights) |
| 7. Edit | Trim, assemble, captions, grade, watermark | FFmpeg, free editors |
| 8. QA | Take review, transcript check, scoring | Local speech-to-text (for example Whisper), FFmpeg contact sheets |
| 9. Publish | Shorts, TikTok, Reels, X | Platform upload pages |

## Protect unreleased work

Free AI tiers may log prompts or train on them. Keep unreleased scripts, characters, rough cuts and assets on your own machine or in tools whose terms you trust. Free AI critique is fine **after** an episode is public.

## Batch repeated shot work

Most post-production steps repeat for every shot: trimming, frame-rate conversion, stripping or extracting audio, probing files, making contact sheets for review, and lip sync. Doing each one by hand, shot by shot, wastes time.

Instead:

1. Put every shot and step in one **shot list** (CSV or JSON) with columns such as `shot_id, step, input, audio, output, params`.
2. Run **one script** over the whole list with FFmpeg doing the work.
3. Write a **summary file** and a **failures file**. Read only those, and re-run just the failed shots.
4. If a step needs a website with no API, do the whole batch in one browser session, not one session per shot.
5. Keep paid API calls behind an explicit approval and a separate flag, so nothing is charged by accident.

Example shot list:

```csv
shot_id,step,input,audio,output,params
001,trim,src/shot001.mp4,,out/shot001_trim.mp4,start=2;duration=6
002,fps,src/shot002.mp4,,out/shot002_25fps.mp4,fps=25
003,extract_audio,src/shot003.mp4,,out/shot003.wav,
001,contact_sheet,out/shot001_trim.mp4,,out/shot001_sheet.jpg,cols=4;rows=3
```

Useful FFmpeg commands for these steps:

```bash
# Trim, starting at 2 s for 6 s
ffmpeg -ss 2 -t 6 -i src/shot001.mp4 -c:v libx264 -crf 18 -an out/shot001_trim.mp4

# Convert to 25 fps
ffmpeg -i src/shot002.mp4 -vf fps=25 -c:v libx264 -crf 18 -c:a copy out/shot002_25fps.mp4

# Extract audio as WAV
ffmpeg -i src/shot003.mp4 -vn -acodec pcm_s16le out/shot003.wav

# Contact sheet: 12 frames tiled 4 x 3
ffmpeg -i out/shot001_trim.mp4 -vf "fps=2,scale=320:-1,tile=4x3" -frames:v 1 out/shot001_sheet.jpg

# Probe a file
ffprobe -v error -show_format -show_streams -of json out/shot001_trim.mp4
```

Adjust the frame sampling in the contact sheet to the clip length.

## Accounts and limits

- One account per person per service.
- Respect free-tier rate and daily limits; queue work instead of working around limits.
- Verify commercial-use terms for every tool and model, including model weights, before publishing.
