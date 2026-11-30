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

- **A long banner in a pan needs a window, not a frame.** On a phone-number banner the reader caught a
  different part of the number each frame, or none, so a per-frame box left digits beside the blur and
  dropped out for whole stretches; the person found three of them by eye after the check passed. Blur the
  union of every sighting within about 0.4 s for the width, widened about a third on each side, with the
  height and centre line taken from the median sighting: a plain union picked up one bad tall box and
  covered half the frame, car included. Capping the height cut real sightings off; don't.

## Finding every frame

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
- **Loop until clean.** Feed each leak back as an anchor, render again and check again; it settled within
  a few rounds per clip. Then look at a before/after sheet of every blurred shot before swapping it in.

## Delivery

- Render blurred clips at the source's size, frame count, frame rate and colour tags (HLG stays HLG), with
  the audio copied, so the NLE accepts them as drop-in replacements. Swap them in with media replace, not
  relink (see `tools.md`).
