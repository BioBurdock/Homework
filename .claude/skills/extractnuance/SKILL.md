---
name: extractnuance
description: Look up a YouTube video from its URL and explain what it is about, including its main topics, key points and nuances. Use when the user gives a YouTube link or asks what a video is about.
allowed-tools: WebFetch, Bash
---

# extractnuance

Find out what a YouTube video is about and report the substance, not just the title.

## Steps

1. **Get the video URL.** If the user didn't give one, ask for it. Accept `youtube.com/watch?v=...`, `youtu.be/...` and `youtube.com/shorts/...` links.

2. **Fetch the page information.** Use WebFetch on the URL and collect:
   - the title and channel name
   - the description
   - the upload date, if shown

3. **Get the transcript if possible.** If `yt-dlp` is installed (check with `command -v yt-dlp`), run:
   ```bash
   yt-dlp --skip-download --write-auto-subs --sub-langs "en.*,pt.*" -o "%(id)s" "<url>"
   ```
   This saves subtitle files without downloading the video. If `yt-dlp` isn't installed or the video has no subtitles, say so and rely on the description and page content.

4. **Summarize** using this structure:
   - **What it's about:** one or two sentences
   - **Main points:** a short bulleted list in the order the video makes them
   - **Nuances:** assumptions, caveats, disagreements or details a quick summary would miss
   - **Source quality:** whether the content comes from the transcript, the description, or only the title, so the user knows how complete the summary is

## Rules

- Base the summary only on what you actually retrieved. If you couldn't get the transcript, say that clearly and don't invent content.
- Don't reproduce long passages of the transcript. Paraphrase.
- Respect the user's preferences in CLAUDE.md, for example giving hints before full answers when the video is an exercise.
