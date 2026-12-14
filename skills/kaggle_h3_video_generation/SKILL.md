# Kaggle MiniMax H3 video generation

## Verify the notebook really ran

- Copy a MiniMax H3 Turbo INT8 notebook that shows real outputs for a short test run, such as generated video files and a run log with timings.

- Treat likes, copies and a rendered success message as popularity, not proof of a run, and check the notebook page for actual output files before you trust it.

- Run a short test segment first and confirm it produces video and audio with no out of memory error before you commit quota to a full episode.

## Set up the session

- Open the copied notebook on the Kaggle account with a GPU accelerator, internet enabled and two T4 cards where that option is available.

- Check the remaining weekly GPU quota before you start and tell the user how much a planned episode will use.

- Stop any other running GPU session first, since one account holds one GPU session at a time, and keep the draft of a stopped notebook so you can return to it.

## Generate each segment

- Generate from a first-frame image, in vertical 9:16 at 480p, with each segment 10 seconds long and 4 steps.

- Start every segment prompt with the same style prefix, in English, so the episode keeps one look across segments: 3D animation movie style, Pixar style, bright colors, high clarity, vertical 9:16.

- Use a spoken line in the segment prompt when the scene needs dialogue, and set its language to the language of the line so lip sync matches.

- Record the time and quota each segment used, and stop the session as soon as the last segment is done so unused quota is not burned.

## Verify the dialogue with WhisperX

- Transcribe each dialogue segment with WhisperX before you deliver the episode, and check that every spoken line falls inside its own 10 second window.

- On Kaggle, install WhisperX, then pin transformers to 4.46.3, restart the kernel, and load the tiny model on CUDA with float16 compute, since a newer transformers version breaks WhisperX with a Pipeline import error.

- Use the local WhisperX install in ~/workspace/whisperx/venv when you transcribe on this machine, and expect the tiny model to miss punctuation and to make homophone errors only.

- When a line is missing from the mixed final cut, transcribe the original segment again before you report the line as missing, since background music can mask a line in the mix while the original segment holds it.

- Keep the user as the final ear for lip sync, since transcription confirms the words and their timing but does not judge whether the mouth matches the line.

## Stitch and mix the final cut

- Run the stitch on Kaggle: ffmpeg is available in the Kaggle notebook (install with apt if it is missing). Upload the music file to the session, stitch and mix there, then download the final cut. Do not download the segments to the local machine just to stitch them.

- The Mac can also stitch (Editroom and DaVinci Resolve are installed there), but only when the segments have already been downloaded to it.

- Stitch the segments in order and upscale the result to 1080 by 1920 for a true vertical final cut.

- Duck the background music to 0.12 in any segment that carries dialogue, since 0.4 left the dialogue in segment 11 16 dB below the music and inaudible.

- Keep dialogue free segments at the established mix of original sound 0.22 plus music 0.9, instead of rebalancing a mix the user already accepted.

- When a dialogue segment is quiet, boost its original sound before you mix it, such as raising segment 28 to 1.5 times its level when its dialogue sat near -35 dB and its peak stayed at -12.2 dBFS with no clipping.

- Pre-render the music track separately with music_duck.py and audio_remix.py before you mux it with the stitched video, since putting 20 atrim tracks in the main concat graph hung for 56 minutes while remixing the audio only and then muxing took about 3 minutes.

- Do not use enable with between(t) ducking when you mix on the local machine, since it failed on local ffmpeg 8.1.2, and pre-render the ducked music track instead.

- Measure loudness with Python sample RMS, since reading volume with -ss at the output end plus volumedetect gave wrong readings.

- When you trim a 10 second segment to a shorter cut, pick the window with the densest sound so dialogue is most likely inside it.

- Tell the user transcription verifies the words and their timing but does not judge lip sync, and ask them to flag any line the cut removed.

- Offer the uncut stitch with every segment at its full 10 seconds as an alternative, so no line is lost to trimming.

- Check the final cut for length, aspect, loudness and sound before you hand it over, and report what was generated and how much quota remains.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Websites

- MiniMax H3 Turbo INT8 notebook at https://www.kaggle.com/code/unlockbulk/minimax-h3-turbo-int8-video-audio for the notebook the route was verified with. Copy it, confirm its test run produced real output files, and do not treat its likes or copies as proof it ran.

## Alternatives for better results

- Ask the user for the first-frame image and the spoken lines before you start, so a segment does not need a second generation to fix a wrong opening frame or a missing line.

- Keep the dialogue free mix unchanged when no segment carries dialogue, instead of rebalancing a mix the user already accepted.
