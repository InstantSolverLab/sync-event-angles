# Two-Phone Event Editor

Turn two recordings of the same event into one MP4. Sync them by sound, choose the microphone you want to keep, and tap between camera angles while the footage plays.

Imagine two guests filming a wedding toast. One gets a wide shot of the room. The other catches the speaker’s expression and has the clearer audio. You can cut to the room when everyone laughs and keep the speaker’s voice continuous through the cut.

## Use it in ChatGPT

1. Download the **skill ZIP** from this repository. Attach the ZIP in a ChatGPT workspace that supports skills and ask, **“Install the Two-Phone Event Editor skill from this ZIP.”**
2. Upload both original recordings in one chat. Try this prompt:

   > Use Two-Phone Event Editor to sync these recordings. Use the wide shot as Phone A and the close-up as Phone B. Let me choose the angles.

3. Download the generated **switcher.html** and open it in a browser that can play H.264 video. The file contains both synchronized previews.
4. Press **Play**. Use **Continuous sound** to audition Phone A and Phone B. Pick the one you want to hear throughout the edit.
5. Tap either camera preview at the moment you want the picture to switch. The outline shows the selected angle. Use **Undo last tap** to remove a switch or **Watch selected cut** to review the sequence.
6. Click **Save edit for export**. This downloads **event-edit.json**, a small file containing your cut times and microphone choice. Attach it to the **same chat** and say, **“Render my finished MP4 using this edit.”** ChatGPT uses the original videos for the export.

## Getting a good sync

Use two continuous recordings with some overlapping footage and a sound both cameras picked up. The cameras can start at different times. The finished edit covers the interval when both were recording.

If the match is ambiguous, find a short, distinctive sound, such as a clap, starting signal, or first piano note. Give ChatGPT its timestamp in each **original** clip. For example, “The same clap is at 00:08.2 in Phone A and 00:03.6 in Phone B.” For a long event where the cameras gradually drift apart, provide a second pair of matching timestamps near the end.

Phone A determines the output orientation. The other angle is fitted inside the frame with padding when needed. The MP4 uses H.264 video at 30 fps and one AAC audio track, in 1920 × 1080 landscape or 1080 × 1920 portrait.

## Add a third camera

Make your first two-camera edit and export the MP4. Start a second pass using that MP4 as **Phone A** and the third recording as **Phone B**. Select **Phone A** under **Continuous sound** to preserve the soundtrack from the first edit. Tap B wherever you want the third view, then tap A to return to your earlier cuts. The second pass covers the overlap between these two inputs.

## Run locally

The ZIP also includes a command-line helper. Extract the archive and open a terminal in the directory containing `SKILL.md`. You need Python 3, NumPy, SciPy, and an FFmpeg installation with `ffmpeg` and `ffprobe` on your PATH.

```sh
python -m pip install numpy scipy
python scripts/event.py prepare "wide.mp4" "close-up.mp4" project
```

Open `project/switcher.html` in your browser, make your cuts, and save the edit. Place the downloaded `event-edit.json` in your current directory, then run:

```sh
python scripts/event.py render project/project.json event-edit.json finished-event.mp4
```

Keep the original recordings in place until rendering finishes. The project stores their paths, and each saved edit belongs to the project that generated it. For manual alignment, `prepare --offset` takes the cue time in B minus the cue time in A, in seconds. For the clap example above:

```sh
python scripts/event.py prepare "wide.mp4" "close-up.mp4" project --offset -4.6
```
