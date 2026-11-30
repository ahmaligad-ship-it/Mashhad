# مشهد (Mashhad)

Arabic, dark-theme Android video editor. Personal app by Ahmed Gad. No source code is published. Formerly مقصّ (Maqass), renamed to مشهد (Mashhad) in November 2026.

- Version: 1.12.1 (versionCode 25)
- Package: com.ahmedgad.maqass
- Android: minSdk 29 (Android 10), targetSdk 34
- Permissions: INTERNET and network state (Gemini assistant), RECORD_AUDIO (voice recording), READ_MEDIA_AUDIO (music), foreground service for export, notifications (export progress)
- Signing: release key, certificate "Maqass, Ahmed Gad", SHA-256 FFD9979CC7C14FD9FB3B6AD982F37D1E15D2B64E6D19DE1A6E94A19610677FB9 (APK signature scheme v2)
- File: Mashhad-1.12.1_0_oq9p.apk (8,773,941 bytes)
- Latest release: https://github.com/ahmaligad-ship-it/Mashhad/releases/tag/v1.12.1

## Features
- Timeline editing: trim and split clips, add clips and images, reorder.
- Music: add audio from your files.
- Text: titles with colors and animation, system fonts.
- Speed control: 0.2x to 100x.
- Layers: image and video overlays, drag on the preview, set start and duration on the timeline.
- Export keeps the source resolution, frame rate and bitrate. No upscaling or downscaling.
- Smart cut: for trim or merge only, copies the video without re-encoding and re-encodes only the first seconds when needed. Falls back to a full same-quality re-encode and shows the reason and method after export. Text, layers, music or speed force a full re-encode.
- Audio studio: extract audio from a video, trim and process audio.
- Wave video: make a video with audio waveforms from an audio file (limit 6 minutes).
- Gemini assistant (optional): turns a typed command into edit steps. You paste your own Gemini key in settings. It sends only your command text and project data (clip numbers, durations, speeds, title text). No video, images or file names. Plan review before running is on by default.
- Drafts, and "Open with" for video files. Export runs as a foreground service with a notification.

## Install
1. Allow installing from your browser or file app.
2. Open Mashhad-1.12.1_0_oq9p.apk and install.

## Verify
apksigner verify --print-certs Mashhad-1.12.1_0_oq9p.apk, then compare the SHA-256 above.
