# Basic color

The goal of basic color in a YouTube video is not a look: it is **correct exposure, neutral white balance
and shots that match**. A look comes after, if at all. This file gives the order of work and the checks;
it gives no target numbers for skin or exposure, because none could be sourced well enough. Read the scopes,
not the screen.

## Order of work

1. **Normalize the footage.** Log or wide-gamut footage looks flat on purpose. Convert it to the delivery
   space first (a color space transform or the camera maker's conversion LUT), then correct.
2. **Exposure.** Set black and white points so nothing important is crushed or clipped, and the subject's
   face sits where it reads naturally. Check with the waveform, not by eye: a laptop screen in a bright room
   lies.
3. **White balance.** Neutral things (a white wall, a grey shirt, paper) should sit with R, G and B together
   on the parade. Skin should look like skin; the vectorscope's skin-tone line is a reference for hue, not a
   target for every face.
4. **Match shots.** Pick a hero shot per scene and match the others to it: same brightness of the face, same
   white balance, same contrast. In multicam, match every angle to one reference camera.
5. **Look (optional).** A creative LUT or a grade, applied the same way to every shot, with its strength
   dialed down if it pushes skin off.

## LUTs: a starting point, not a grade

- A **conversion LUT** (log to Rec.709) is technical: it belongs to the camera and profile it was made for.
  Use the right one, then correct exposure and balance after or before it as your tool's node or layer order
  requires.
- A **creative LUT** is a look. Applied on footage that is not normalized and balanced first, it amplifies
  the errors.
- Never stack LUTs blindly, and never trust one LUT for footage from different cameras.

## Consistency is the priority

- Viewers notice a jump in skin color or brightness between two cuts of the same scene more than a slightly
  imperfect grade. Match first.
- Lock camera settings while recording (manual white balance, exposure and ISO) so each clip does not drift
  on its own. Auto white balance under mixed light changes mid-shot.
- Screen recordings and graphics need no grade: leave them untouched so text stays crisp and colors
  match the brand.

## Building a channel LUT from the owner's photos

Learned grading a 4K car how-to shot on an action camera plus two iPhones **[house]**.

- **Measure, don't eyeball.** Take one frame from the middle of every clip on the timeline, not from the
  source files. Per camera, measure in L*a*b*:
  - black (p1 L*), mid (p50) and top end (p99);
  - the percentage of clipped pixels;
  - the median a*/b* of near-grey mid-tone pixels: that is the camera's cast.
- **Use the owner's graded photos as the target.** Measure them the same way. On that job they read: greys
  a* ~0 / b* −2 (neutral to slightly cool), p99 83–91, blacks 2–3. Each camera's LUT goes from its own
  numbers to those.
- **One LUT per camera, built in three steps:**
  1. White balance as channel gains in linear light, so both cameras land on the same grey.
  2. A tone curve on luma (hue kept) with a soft shoulder.
  3. Saturation in the mids only.
  Check the result by applying the `.cube` to every frame with ffmpeg `lut3d` and measuring again.
- **The white-balance gains raise the top end.** On that job, the first shoulder left p99 higher than
  before. Lower the knee until p99 lands in the target range. Ship a "bright" variant alongside: the matched
  look can read dim next to typical YouTube footage.
- **Keep scene exposure.** Under-car shots are dark because they are under a car. A camera LUT fixes the
  camera, not the scene; a shot that needs light gets a per-clip nudge.
- **Check every source's tags before grading:**
  - An HLG iPhone clip in a Rec. 709 timeline must be tone-mapped by the NLE before its LUT goes on. An
    ffmpeg build without `zscale` cannot measure it; say so.
  - An agent render without color tags makes the NLE guess. Tag it with a metadata-only remux:
    `-c copy -color_primaries bt709 -color_trc bt709 -colorspace bt709 -movflags +write_colr`.
- **Look at the frames while grading,** not only the numbers. On that job the review caught a readable
  plate that no metric would flag.

## Delivery

- **SDR for YouTube is BT.709** **[YT-encoding, official]**. Export with the color space tagged so players do
  not guess.
- **HDR** needs HDR metadata in the file (PQ or HLG transfer, Rec. 2020 primaries); viewers on non-HDR
  devices see an SDR conversion, which you can guide with a LUT **[YT-HDR, official]**. If you are not sure
  you need HDR, deliver SDR.
- Check the export on a phone before publishing: most dark scenes that "looked fine" on the monitor get
  crushed there.

## Sources

- **[YT-encoding]**: YouTube Help, "Recommended upload encoding settings" (BT.709 for SDR). https://support.google.com/youtube/answer/1722171
- **[YT-HDR]**: YouTube Help, "Upload High Dynamic Range (HDR) videos". https://support.google.com/youtube/answer/7126552
- For scopes and node order in a given tool, its own manual: DaVinci Resolve Reference Manual (Color page), Adobe Premiere Pro's Lumetri Color and Lumetri Scopes help, Final Cut Pro's color correction help.
