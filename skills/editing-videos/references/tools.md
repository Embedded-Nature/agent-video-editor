# Applying the craft in your tool

The craft in this skill does not depend on a tool. This file maps it onto what the agent actually has:
an NLE that a person drives, ffmpeg, Remotion or HyperFrames. When a tool's own rules clash with this skill,
the tool wins on mechanics (file formats, APIs, rendering) and this skill wins on editorial matters
(pacing, levels, when to use a graphic). Say so in the delivery.

## Contents

- [Which route fits](#which-route-fits)
- [NLEs: Premiere Pro, DaVinci Resolve, Final Cut Pro, CapCut](#nles-premiere-pro-davinci-resolve-final-cut-pro-capcut)
- [ffmpeg](#ffmpeg)
- [Remotion](#remotion)
- [HyperFrames](#hyperframes)
- [The same rule in each tool](#the-same-rule-in-each-tool)
- [Delivery and cleanup](#delivery-and-cleanup)
- [fcp-mcp-server in practice](#fcp-mcp-server-in-practice)
- [Sources](#sources)

## Which route fits

| The agent has | It can produce | Best for |
|---|---|---|
| Only the person's NLE (no API access) | An edit decision list, a marker list, caption files and step-by-step instructions | Most YouTubers: the person keeps editing in their tool |
| A shell with ffmpeg | The finished file: trims, concatenation, crops, captions burned in, audio mix and master | Shorts from long videos, podcasts, quick talking-head cuts, any batch job |
| A Node project with Remotion | React compositions rendered to video | Videos built from data, templates, animated captions |
| HyperFrames and its skills | HTML compositions rendered to video, with lint and checks | Narrated explainers and tutorials, motion graphics; the reference pipeline in [`narrated-screen-tutorial.md`](../recipes/narrated-screen-tutorial.md) |

Whatever the route, the review is the same: [`../review-checklist.md`](../review-checklist.md).

## NLEs: Premiere Pro, DaVinci Resolve, Final Cut Pro, CapCut

The agent usually cannot click in the NLE, but it can do most of the thinking: read a transcript, decide
the cuts, and hand back something the NLE imports.

**What to hand back:**

1. **An edit decision list (EDL, CMX3600).** Premiere and Resolve import it as a timeline. One event per
   line: event number, reel, track, transition, source in, source out, record in, record out, all in
   timecode at the project's frame rate (24 fps in this example).

   ```text
   TITLE: talking-head-cut-v1
   FCM: NON-DROP FRAME

   001  A001     V     C        00:00:04:12 00:00:11:03 00:00:00:00 00:00:06:15
   * FROM CLIP NAME: A001.mov
   002  A001     V     C        00:00:13:20 00:00:21:00 00:00:06:15 00:00:12:19
   * FROM CLIP NAME: A001.mov
   ```

   EDLs carry cuts and simple dissolves, not effects, text or audio mixes. Check the frame rate and whether
   the footage is drop-frame before writing timecode.
2. **A marker list** (timecode + note) for what the person should do by hand: "punch-in to 115 % here",
   "b-roll of the street from 02:14 to 02:19", "duck music 10 dB under this line".
3. **Caption files** (`.srt` or `.vtt`): every NLE imports them, and YouTube accepts them directly.
4. **Instructions per step**, in the NLE's vocabulary, with numbers: "Essential Sound › Music › Ducking,
   reduce by 12 dB", not "lower the music a bit".

**Things that differ by NLE:**

- **Premiere Pro**: Text-Based Editing (cut by deleting transcript text), Essential Sound with auto-ducking,
  Lumetri scopes, multicam source sequences.
- **DaVinci Resolve**: the Cut and Edit pages for editing, Color page with scopes and color management,
  Fairlight for audio; multicam clips; a scripting API for automation where available.
- **Final Cut Pro**: magnetic timeline, multicam clips with an angle editor, roles for audio stems.
  FCPXML is its interchange format. Write that timeline with
  [fcp-mcp-server](https://github.com/DareDev256/fcp-mcp-server), then stop. Do not hand-author the
  XML. The user imports it in Final Cut and exports 4K. Do not use the older
  [dreliq9/fcp-mcp](https://github.com/dreliq9/fcp-mcp) package for new work.
- **CapCut**: auto captions and templates aimed at vertical; good for Shorts, limited for long edits.

Feature names and menus change between versions. When giving instructions, say which version you assume,
and prefer telling the person the target (a level in LUFS, a duration in frames) over a menu path.

## ffmpeg

Enough for a whole edit when the edit is mostly cuts. Re-encode when you need frame accuracy: `-c copy`
only cuts on keyframes.

```bash
# Trim a segment, frame-accurate (re-encodes)
ffmpeg -ss 00:01:04.40 -to 00:01:31.00 -i in.mp4 -c:v libx264 -crf 18 -c:a aac -b:a 384k -ar 48000 seg01.mp4

# Join segments with the same codec settings (list.txt: one "file 'segNN.mp4'" per line)
ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4

# 16:9 to 9:16, centered crop, then scale to 1080x1920
ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:a copy vertical.mp4

# Burn captions from an .srt into the picture
ffmpeg -i vertical.mp4 -vf "subtitles=captions.srt" -c:a copy captioned.mp4

# Music ducked under the voice with a sidechain compressor
ffmpeg -i voice.wav -i music.wav -filter_complex \
  "[0:a]asplit=2[vo][sc];[1:a]volume=0.1[bed];[bed][sc]sidechaincompress=threshold=0.03:ratio=6:attack=20:release=500[duck];[vo][duck]amix=inputs=2:duration=first:normalize=0[mix]" \
  -map "[mix]" mix.wav

# Export one frame for a thumbnail base
ffmpeg -ss 00:02:14 -i in.mp4 -frames:v 1 frame.png
```

- The centered crop is a start: for a person who moves, crop per shot on the subject (see
  [`shorts-from-long-form.md`](../recipes/shorts-from-long-form.md)).
- `volume=0.1` is about -20 dB; compute it from measured levels instead (`audio-and-sfx.md`).
- Master the final file with the two-pass `loudnorm` in `audio-and-sfx.md`.
- Measure before deciding: `ffmpeg -i in.mp4 -af ebur128=peak=true -f null -` for loudness,
  `silencedetect` to find pauses worth cutting.

## Remotion

A React component per scene, rendered frame by frame **[Remotion]**.

- **Cuts and trims**: `<Sequence from durationInFrames>` places a piece on the timeline; `<OffthreadVideo>`
  or `<Video>` with `trimBefore` and `durationInFrames` picks the part of the source.
- **Ducking and fades**: `volume` accepts a function of the frame, so a fade or a dip under the voice is an
  `interpolate()` over frames.
- **Captions**: `@remotion/captions` parses `.srt` (`parseSrt`) and groups word timings into pages
  (`createTikTokStyleCaptions`), which fits the social caption style in `graphics-and-text.md`.
- **Never-empty graphics**: drive each element's entrance from the word timings, not from a fixed stagger.
- Master the rendered file with ffmpeg afterwards.

## HyperFrames

HTML compositions with `data-*` timing attributes, rendered deterministically, with its own skills for
each job **[HyperFrames skills]**. Load order:

| Step | Skill | What for |
|---|---|---|
| Entry | `hyperframes` | Always first: reads the project state, writes `BRIEF.md` or runs its `workflow` |
| Workflow | `general-video` (or the one the brief names) | Owns the deliverable end to end: plan, storyboard, build, review |
| Contract | `hyperframes-core` | Before writing HTML: `data-start`, `data-duration`, `data-media-start`, tracks, sub-compositions, determinism; recipes in `references/creator-editing-recipes.md` |
| Direction | `hyperframes-creative` | Brand skin (`frame.md` / `design.md`), narration, beat plan |
| Media | `media-use` | Resolve music, SFX, images and icons; transcribe; TTS |
| Motion | `hyperframes-animation`, `hyperframes-keyframes` | Animation rules and blueprints; zoom and punch-in on an inner wrapper |
| Blocks | `hyperframes-registry` | Before hand-drawing anything with a name (chart, terminal window, transition) |
| Mix | `hyperframes-audio` | Fades, voiceover carve of the music, automation, buses |
| Review and render | `hyperframes-cli` | `lint`, `check`, `snapshot`, `preview`, `render` |
| Notes on a built cut | `hyperframes-studio` | Questions and adjustments with the person; safe zones |

How the narrated tutorial pipeline uses it (a generator that writes the compositions and fails on broken
rules) is in [`hyperframes-generator.md`](../recipes/narrated-screen-tutorial/hyperframes-generator.md).

## The same rule in each tool

| Rule | NLE | ffmpeg | Remotion | HyperFrames |
|---|---|---|---|---|
| Cut out a pause | Delete the gap / ripple delete; EDL event boundaries | Trim segments and concatenate | Two `<Sequence>` pieces with different `trimBefore` | Two `<video>` pieces with different `data-media-start` |
| J or L cut | Unlink audio and extend it under the next shot | Offset the audio segments against the video ones | Audio `<Sequence>` starting before or ending after the video one | `<audio>` with its own `data-start` and `data-duration` |
| Punch-in | Scale 110–120 % on the clip | `crop` + `scale` on that segment | `transform: scale()` on a wrapper | Tween on an inner wrapper, never on the `.clip` |
| Music under voice | Auto-ducking or volume keyframes | `sidechaincompress` | `volume` as a function of the frame | `scripts/carve.mjs` from `hyperframes-audio` |
| Captions | Import `.srt`, style in the captions track | `subtitles=` filter | `@remotion/captions` | A caption track per `hyperframes-studio` |
| Master to -14 LUFS | Loudness meter + limiter on the master | Two-pass `loudnorm` | Render, then ffmpeg | Render, then ffmpeg |

## Delivery and cleanup

Learned finishing a 4K garage job **[house]**. The editable master stays the timeline (the FCPXML or the
NLE project); see `audio-and-sfx.md`.

- **Resolution.** If the camera files are 3840×2160, the editable timeline and the YouTube export stay 4K.
  A 1080p render is a preview. Exporting a 1080 timeline cannot be upscaled back to the camera.
- **Cleanup.** Agent renders and segment encodes can be trashed after publish. Never trash `Movies/exports`,
  camera masters, or a sequence that is not finished. On the job that set this, the exhaust cut was deleted
  with the finished oil and filter renders and had to be restored.

## fcp-mcp-server in practice

Learned trimming, levelling and cleaning up a 4K Final Cut project **[house]**. Run the Embedded-Nature fork
at a pinned tag. It is upstream 0.36.1 plus the clip_path tools below, sent upstream as a PR:
`uvx --from git+https://github.com/Embedded-Nature/fcp-mcp-server@v0.36.1-en.9 fcp-mcp-server`.
Upstream releases are merged into the fork, so pin a tag, never a branch.

- **Final Cut must export.** Saving only updates the library, which the agent cannot read. After every
  round in Final Cut, the person exports XML (File › Export XML…) into the project folder. New versions of
  Final Cut write a `.fcpxmld` bundle, and the timeline is its `Info.fcpxml`.
- **Name every version you hand back.** Final Cut matches an imported project by its uid, so an edited
  export that keeps the old name and uid imports looking like the old version. Finish each build with
  `edit.set_project_name` (new name, fresh uid), e.g. "… Q" for version q.
- **Work on a copy.** Copy `Info.fcpxml` into a work folder. Each server call writes a new numbered file
  there: outputs must be new paths under the input's folder. Copy the last one out under a new name, and
  never overwrite the person's export.
- **Address clips by `clip_path`, not by name.** Final Cut gives every bladed piece the same name. A name
  reaches only the last piece (`split_clip`, `trim_clip`) or the first (`delete_clips`).
  - `inspect.list_keyframes` prints each clip's exact path. Split, trim, delete, `set_keyframes`,
    `set_audio_enhancements` and `replace_media` all take it.
  - Resolve every path before a batch: deleting a clip shifts the `[n]` of later siblings.
- **The dialogue chain goes in the XML:** use `edit.set_audio_enhancements` (Voice Isolation, Loudness, Noise
  and Hum Removal, EQ preset). Final Cut stores these in an `<audio-channel-source>` per clip, amounts as
  fractions (0.35 is 35%).
  - Apply them to the talking clips only, never the car.
  - Mirror the settings the person used on earlier videos; they are in their old exports.
- **Swap media with `edit.replace_media`, never `relink_media`.** Relinking rewrites only the path, and
  Final Cut matched the old asset by uid and kept the old file. `replace_media` gives the clip a new asset
  with its own probed format, keeping its timing, speed, fades, markers and connected clips.
- **LUTs:** use `edit.set_custom_lut` with the `.cube`. It writes Final Cut's Custom LUT effect the way
  Final Cut does: the LUT param is Motion's encoding of an archived `"<id>:<name>"`.
  - **The id is Final Cut's own, not the file's MD5.** On Final Cut 12, a file whose MD5 is `97f8b346…` was
    registered as `c8adacad…`.
  - The first time, the tool writes a placeholder and every clip shows "Offline". The person chooses the
    `.cube` once in any one clip and exports. Run the tool again on that export: it reuses the id Final Cut
    wrote, and every clip resolves.
  - Final Cut keeps that LUT for good. Later imports with the same name resolve, so keep LUT files and names
    stable, and make new looks as new names.
- **Speed ramps:** `edit.set_speed_curve` with `accept_fcp_export: true`. Without the flag it refuses every
  clip of a graded Final Cut timeline (a static LUT, chapter markers, Final Cut's two-point smooth2 maps, odd
  source timebases). Keyframes are whole frames; `ripple: false` keeps the length, so solve the hold speed
  for the source the clip must cover.
- **A ramp map must look like Final Cut's own.** A map covering only the visible clip, on mixed fine
  timebases, froze Final Cut 12.3 when the clip was clicked: its audio retiming reads past the clip's ends
  and sampled the curve there without end. en.9 writes the map from media start to media end on Final
  Cut's 1/120000 s tick. Ship a no-ramp fallback with the first ramped version.
- **When Final Cut freezes, read its hang report** before guessing: `/Library/Logs/DiagnosticReports/Final
  Cut Pro_*.hang` is readable and names the stuck call (there, `OZSpline::sampleSplineSegments` under
  `FFRetimingAudioEffect`).
- **J and L cuts:** `edit.set_split_edit` with `audio_lead` / `audio_lag` in frames, written as Final Cut's
  `audioStart` / `audioDuration`. It needs source handles and refuses retimed clips.
- **Roll a cut** with two `trim_clip` calls, ripple on: the outgoing clip's `trim_end` and the incoming
  clip's `trim_start` by the same `±Nf`. The sequence length and every later clip stay put.
  - Never touch Final Cut's LUT store: it is another app's sandboxed data.
- **Other effects with encoded settings:** use `edit.copy_filters`. Have the person apply the effect once
  in Final Cut and export, then copy that exact element onto the other clips.
- **Markers:** fix wording with `mark.edit_markers`, matching the marker's exact text. Splits drop the
  markers inside a removed range, so count markers before and after, and add lost ones back with
  `mark.add_marker`.
- **Validate the person's export first.** `diagnose.validate_timeline` reports flash frames and duplicate
  frames that are already in their edit. Run it on the export and again on your output, so you only claim
  the problems you introduced. Spine elements you did not touch should match the export byte for byte;
  diff them to prove it.
- **Final Cut's own fades:** its exports write audio fades as `<fadeIn>`/`<fadeOut>` inside `adjust-volume`.
  Prefer them to keyframed fades when the tool offers them.

- **Swapping a clip back to media the library already holds: reuse the library's uid.** `replace_media` gives
  the asset a new uid, and Final Cut refuses a file it already knows under another one ("cannot be imported again
  with a different unique identifier"). Take the uid from an earlier version that used the file and set it on the
  new asset.
- **Tiling stills from a ProRes render with ffmpeg:** they decode as 16-bit RGB while camera files decode as 8-bit,
  and a mixed image sequence stops after the first frame. Add `format=rgb24` to each extraction.

## Sources

- **[Remotion]**: Remotion docs, `<Audio>` and `<OffthreadVideo>` (`trimBefore`, `durationInFrames`, `volume` as a function), and `@remotion/captions` (`parseSrt`, `createTikTokStyleCaptions`). https://www.remotion.dev/docs/
- **[HyperFrames skills]**: `hyperframes/SKILL.md`, `general-video/SKILL.md`, `hyperframes-core`, `hyperframes-audio` ("Voiceover carve"), `hyperframes-cli`, `hyperframes-studio` § 4. https://github.com/heygen-com/hyperframes
- **ffmpeg filters**: https://ffmpeg.org/ffmpeg-filters.html (`subtitles`, `crop`, `sidechaincompress`, `amix`, `loudnorm`, `ebur128`, `silencedetect`).
- **CMX3600 EDL**: the event format (event, reel, track, transition, source in/out, record in/out) is the one Premiere and Resolve import; check your NLE's import options for frame rate and reel names.
- **[fcp-mcp-server]**: https://github.com/DareDev256/fcp-mcp-server — write the Final Cut timeline with this server, then stop. The user imports the XML in Final Cut and exports 4K.
- **[house]**, delivery and cleanup: a 3840×2160 camera stays 4K on the timeline and the YouTube export; a
  1080p render is a preview. After publish, only agent renders and segment encodes are trash. `Movies/exports`,
  camera masters, and an unfinished sequence stay.

- **Build the next version from the NLE's own export when the person has one.** A Final Cut export carries Final
  Cut's own media identities and drops unused assets. Swapping media into that file, instead of into the last file
  you wrote, avoids the duplicate-media import errors.
