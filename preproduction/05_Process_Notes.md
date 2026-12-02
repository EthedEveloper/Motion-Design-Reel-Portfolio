# Project 03 - Process Notes: the reel

## What I did, in order
1. Read the three submitted `.aep` files directly to identify
   each project: Animation Basics (comp "anima", 900 x 900,
   10.00 s), Workshop 06 (comp "Integrity Logo - One Gesture
   v5", 1920 x 1080, 8.00 s), Workshop 07 (comp
   "RISE_Desert_Dawn_5s", 1920 x 1080, 5.00 s).
2. Watched the three uploaded mp4 renders frame by frame and
   checked their length, size, and frame rate with ffprobe:
   RISE 5.00 s at 1280 x 720, Integrity 3.55 s at 1920 x 1080,
   Animation Basics 10.00 s at 900 x 900.
3. Corrected the RISE note: the uploaded RISE does not lose its
   end card. It fades to white because that is a transition into
   its tagline end card, "EVERY DAY STARTS UP." on white, which
   holds to the last frame. The 1920 x 1080 preview render ends
   differently - it holds the title scene instead. The reel uses
   the uploaded render because it is the piece as submitted,
   upscaled to 1920 x 1080. The preview is kept in `02_Assets/`
   as `RISE_polished_1920.mp4` so the two endings are easy to
   compare.
4. Converted Integrity from 29.82 fps to 30 fps. Its lockup only
   holds for a moment in the 3.55 s render, so the reel freezes
   its last frame for 1.00 s. The source comp is 8.00 s long;
   the supplied render is 3.55 s.
5. Framed Animation Basics without cropping or stretching it:
   the 900 x 900 square is shown at 1080 x 1080, centred, over
   a blurred copy of itself stretched to fill the 1920 x 1080
   frame, so the dark green background reaches the edges.
6. Made the intro and outro cards in the RISE colours (night navy,
   sand text, gold rule) so the reel opens and closes the same way.
7. Cut the reel in this order: intro 3.00 s, RISE 5.00 s,
   Integrity 3.55 s + 1.00 s freeze, Animation Basics 10.00 s,
   outro 2.00 s. Total 24.57 s.
8. Built the reel assembler script, which imports the three
   source `.aep` files, builds the intro and outro title cards,
   and nests everything into a Reel comp in the same order, with
   the same Integrity freeze and the same square framing for
   Animation Basics.
9. Wrote the reel brief, brainstorm, and storyboard, and the
   per-piece briefs, storyboards, and process notes for Behance.

## Decisions, and why
- Order: RISE, then Integrity, then Animation Basics. RISE opens
  because its night sky matches the name card and the dawn is the
  strongest opening image. Integrity sits in the middle because
  its white background follows RISE's white tagline card without
  a visible cut, and its short length resets the pace. Animation
  Basics closes because it is the longest piece and the only one
  with a story arc, and its fireworks are the high note.
- No title cards between pieces. The pieces already end on their
  own titles, so extra cards would repeat them.
- No music or voiceover. The pieces were built to work silent,
  and the reel has to work the same way on muted autoplay.
- Silent reel, no audio track. The uploaded clips carry a silent
  audio track, which was dropped rather than kept.
- 1920 x 1080 throughout. RISE was upscaled from 1280 x 720,
  not cropped. Animation Basics was not upscaled to fill the
  frame, because that would crop the ring and the fireworks;
  it is centred over a blurred fill instead.

## What I would do next time
- Render every piece with a proper end-card hold in After Effects,
  so the uploaded file and the preview are the same file, and a
  reel cut does not have to swap sources.
- Give the Integrity lockup a longer hold in the piece itself,
  not just in the reel, so it can be posted on its own without
  a freeze. The source comp is 8.00 s, so the hold is already
  in the project - the render just needs a longer work area.
- Render Animation Basics at 1920 x 1080 as well as square, so
  the reel does not need a blurred fill to frame it.
