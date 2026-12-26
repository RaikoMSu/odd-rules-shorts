# Music, beat mapping and the final mix

**Brief.** Cut an 18-second latch-and-terrace montage around a measured pulse. Keep the latch recognizable and deliver an equally coherent effects-only version.

## Choose and clear the source

- Use only original or explicitly authorized recordings, performances and music. Check the composition, master, synchronization, territory, platforms, duration, credit and commercial-use rights. Do not fetch or recreate protected music, melodic hooks or instrumental passages. A reference can describe pacing without transferring its music.
- For **new original music**, default to the Sound plugin (`audiogen:generate-audio`) when available and permitted. Respect an explicitly chosen production method. If the plugin is unavailable, use an authorized local original workflow or provide a score brief and clean no-music mix. Never start paid work. If only planning was requested, return a brief, no generation.
- Note sample rate, track version, tempo source and whether a value is measured or just proposed. Use dialogue, ambience, effects and music stems where available. Keep the raw recording intact.

## Measure before syncing

Mark a clear downbeat as time `t0`. Check several bars by ear and waveform. With `N` beat intervals between two measured onsets, `BPM = 60 × N / elapsed_seconds`. Count intervals, so 17 marked beats give 16 intervals. Check half-time and double-time interpretations against accents. Mark tempo changes separately. For rubato or speech, place local markers directly.

Example **synthetic** grid at 30 fps. Onsets 0.200 s and 8.200 s span 16 intervals. That gives 120 BPM, 0.5 s per beat and 15 frames per beat. The first downbeat is frame 6. For constant tempo use `round((t0 + k × 60 / BPM) × fps)` with zero-based beat index `k`. Beats 4 and 8 fall at frames 66 and 126. Compute from absolute times to avoid rounding drift. Use actual timestamps for variable-frame-rate material. Verify the last downbeat as well as the first.

Use strong accents for reveals and lighter subdivisions for detail inserts. Keep reaction holds and intelligible speech even if a cut goes off grid. Log intentional offsets. Check actual exported contact cues against picture, with one frame as an initial tolerance for hard impacts unless the brief says otherwise.

## Mix and measure

1. Repair dialogue gently and match speaker levels. Keep consonants clear. Trim clicks at edit boundaries and use room tone across speech cuts. Add [effects](sfx.md) to support motion, then bring in music below words. Automate ducking by ear without pumping. Preserve the intended silence before an Odd Rules reveal.
2. Play the whole mix through a loudness and true-peak meter. Record integrated LUFS, highest dBTP, any overload, channel layout and delivery spec. [ITU-R BS.1770](https://www.itu.int/rec/R-REC-BS.1770/en) defines measurement methods. Follow the actual client or platform spec. An example **internal** starting target is −16 LUFS integrated ±1 LU and true peak at or below −1 dBTP. These are editorial choices, never universal platform requirements.
3. With a compatible local FFmpeg build an optional read-only pass is `ffmpeg -hide_banner -i "final cut.mp4" -map 0:a:0 -af ebur128=peak=true -f null -`. Read the final integrated and true-peak summary for the intended audio stream. If no meter or render is available, mark values **unmeasured**. Never infer loudness from a volume slider.
4. Recheck the encoded delivery on headphones and a small speaker in mono at low volume. Verify dialogue against the transcript, intentional silence, no clipped peaks, no lost effects and sync through the end. Keep a dialogue-plus-effects version or an effects-only fallback for a silent narrative.

**Acceptance.** Supply a cue sheet with measured anchors, frame rate, beat indices, intended offsets and actual deviations, plus source permissions and the measured export log. Confirm the no-music version still conveys the story. Fail an invented BPM, an uncleared track, masked dialogue or an untested claim of compliance.
