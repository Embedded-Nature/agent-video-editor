# Privacy blur: plates, signs and phone numbers

Learned blurring a 4K car how-to: the owner's licence plate in garage and drive-by shots, a street sign, and
a business phone number on a building passed in a pan **[house]**. Text detection and tracking used Apple
Vision; the blurred files went back into Final Cut as media replacements.

## What to blur, and how tight

- **Agree the list first.** Ask for "must-blurs" (the owner's plate, phone numbers, addresses, faces of
  bystanders) before scanning. Shop signs and other public text are usually left alone.
- **On a car channel the car is the subject.** Fit the blur to the plate: pad about a quarter of the plate
  height vertically and half that horizontally, with a feather of about 6% of the plate height. A blur three
  or four times the plate hides the bumper the video is about.
- **Loose targets can be loose.** A sign on a building in a fast pan is fine with a wider pad and the union
  of every tracker's box for that frame. Ask the person which targets need the tight fit.

- **A long banner in a pan: follow the whole number, frame by frame.** The reader caught a different part
  of a phone-number banner each frame, or none behind trees, and its tracker drifted into tall boxes, so a
  per-frame box left digits beside it. A half-second union of sightings covered the digits but blocked half
  the frame and the car, and the person rejected it. What worked: seed the full number from the frames
  where the reader got all of it, follow it with template matching (scale on, matching on the part still
  in frame as it leaves), use only those boxes where they exist, and run a box near the left or right edge
  out to the edge.

## Finding every frame

- **Check every clip the car is in for its plate, not only the clips you blurred for something else.** A drive-by
  blurred only for a banner had the owner's plate readable for four frames as the car passed, and again, smeared and
  small, as it drove away. It had been in three delivered versions before anyone noticed.
- **"Too small to read" is the viewer's call, not yours.** A drive-by plate about 20 px wide at 4K was left
  unblurred as unreadable, and the person read it on their screen, along with a cold-open clip nobody had checked
  for a plate. If the characters can be told apart at full resolution, blur them. Check the hook and the closing
  drive-bys as carefully as the middle.
- **A plate ~20 px wide defeats both the template tracker and a bright-blob detector.** The template loses it in
  a few frames, and a blob search drifts to exhaust tips and reflectors. Measure the plate centre on exact frames
  under a 2x grid (every 4 frames, more where the car turns), interpolate a box per frame along that path, and size
  it at about twice the plate so a few pixels of error can't uncover a letter.
- **On a fast pan, box every frame, not every other frame.** With the camera panning about 60 px a frame, the
  midpoint of two hand-placed boxes lagged the plate, and the last character showed past the blur's leading edge.
  Measure every frame through the fastest part, and widen the box on the side the plate is moving toward.
- **Check the person's export, not only your render.** Look at the plate frames again in the NLE's export, and
  check its frame count against the timeline. If it's shorter, ask before calling it a mistake: one export ended
  31 frames early because the person had cut off engine noise on purpose.
- **Grab check frames by seeking, not by decoding from the start.** `select=eq(n,K)` from frame 0 decodes the whole
  file for every frame: ten frames near the end of a 16-minute 4K export kept every core busy for minutes and
  heated the person's machine. Seek to a few frames before the target and count from there
  (`-ss (K-6)/fps -i … -vf select=eq(n\,6)`), with `-threads 4`. Check the first grab against a slow one.
- **A smeared, shaking plate won't follow.** Template matching lost a motion-blurred plate within a frame. Place it
  by hand in every frame (measure the even frames, interpolate the odd ones) and feed the boxes straight in as exact
  anchors. Measure on exact frame numbers (`select=eq(n,K)`): seeking by time landed a frame off, and two boxes built
  from it missed the plate.

- **Put a seed on the frame the box was measured on.** A reader's sample time, taken by seeking, sat one frame from the
  frame it read. On a banner sliding 3% of the frame width per frame, the seed and everything followed from it ran one
  frame behind, and the first digits stayed readable beside the blur. Snap each seed to its exact frame index and
  check one followed box against a gridded zoom of that frame before rendering.
- **Readers miss far and small text.** Neither Vision's text reader nor its detector found a plate a few
  dozen pixels wide, even upscaled. Review every used clip by eye on a contact sheet, and seed what the
  reader misses by hand: one box at a few times, then follow it with template matching (normalised
  cross-correlation, working size with the box about 60 px wide, template refreshed every few frames,
  stop when the match drops under about 0.5). Turn scale search off for things that don't change size
  in frame (a building sign), or the box drifts.
- **Trackers let go at the frame edge,** while a person can still read the half-plate leaving. From the
  last tracked box near an edge, keep matching only the part still in frame and stop below about 12%
  visible. Anything under that matches paint as well as plate and the blur crawls along the car.
- **Keep each hand seed in its own window** (halfway to the neighbouring seeds) and out of stretches the
  reader already tracks, or a drifting track overwrites a good one.
- **Analyse at the source size.** Analysing a 4K file at 1080p lost text that was readable at full size.

## Blurring

- **Feather outward from the full padded box,** before clipping to the frame. Feathering inward from a box
  already cut by the frame edge left a readable ghost at the edge.
- **With no hold, compare times with a tolerance.** A track with hold 0 (so nothing lingers past the plate) left its
  first and last frames unblurred: anchor times were rounded to five decimals, the decoder's frame times were not,
  and an exact time match missed by microseconds. Allow about a millisecond either side.
- **Boxes used as given stay as given.** Edge-follow and hand-seed boxes already fit the object; padding
  them again, or snapping them to a full plate size, blocked the car or kept the blur from leaving frame.

## Checking: every frame, by detail, not by reading

- **Check every frame at the real frame rate.** A check that sampled every other frame, and one that
  compared ffmpeg and AVFoundation frames (one rounds a time forward, the other back), both reported
  clean while a plate was readable. Decode source and render together, in step, and fail if they drift.
- **Reading is not enough.** Vision can't read text cut by the frame edge, but a person can. In each box
  where the target is (or was within about 0.3 s), compare edge energy (CIEdges, mean) between source and
  render. A properly blurred plate kept 0.1–3% of its detail; a readable ghost kept 11–17%. Flag anything
  over 8% where the source had real detail. Render the measurement in float: 8-bit rounding hid the
  difference, and clamp to the extent so the frame border doesn't count as an edge.
- **Don't loop on targets you placed by hand.** The detail check flags anything with detail within 0.3 s of a
  sighting. Fed back as anchors, those flags became new sightings, and each round walked a plate blur 0.3 s further
  back, until it sat over the car for 1.7 s. For hand-placed targets render once, scan once, and judge each flag by
  eye (box before the plate appears, or after it leaves, is fine).
- **Defined means about 1.4x the text height.** A fitted pad of half the box height each side still read as a block
  over the building; 0.2 (with short holds, so nothing lingers at the edge) read as a clean bar on the number.
- **Loop until clean.** Feed each leak back as an anchor, render again and check again; it settled within
  a few rounds per clip. Then look at a before/after sheet of every blurred shot before swapping it in.

## Delivery

- Render blurred clips at the source's size, frame count, frame rate and colour tags (HLG stays HLG), with
  the audio copied, so the NLE accepts them as drop-in replacements. Swap them in with media replace, not
  relink (see `tools.md`).
- **A new blur version needs a new file, not a copy.** Final Cut knows media by file name, size and creation
  date, not by path. A byte-identical copy in a new folder was refused on import ("cannot be imported again
  with a different unique identifier"). Point the new version at the asset the library already has, or render a
  genuinely new file.
