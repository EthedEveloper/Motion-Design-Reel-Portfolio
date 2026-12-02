# Project 03 - Creative Brief: Motion Design Reel

## One line
A 24.6-second portfolio reel for Ethan Carr: my name first, then
three pieces in one arc - RISE, The Integrity Project, and
Animation Basics - then a short thank-you card.

## Why these three
These are the three pieces I chose for the reel, from the .aep
files I submitted with it. RISE is a scene: a desert dawn, one
sun, one light change, one word. The Integrity Project is a real
logo on a real mark: a red and blue spike ring that grows in one
gesture and resolves into a navy serif lockup. Animation Basics
is an interface moment: a download button that gets clicked,
counts down as a progress ring, and celebrates with fireworks.
Together they show range without changing style: flat vector
shapes, one palette per piece, easy ease, and a still end card.

## Specifications
- Length: 24.57 seconds (737 frames at 30 fps)
- Size: 1920 x 1080, 30 fps, H.264 / .mp4, silent
- Master file: `Project03_Reel_Carr_Ethan.mp4` in this folder
- After Effects master: `03_After_Effects/Reel_Assembler.jsx`
  - It imports the three source `.aep` files in this folder
    (Animation Basics, Workshop 06, Workshop 07), builds the
    intro and outro title cards, and nests everything into a
    Reel comp in the same order as the mp4. Run it in After
    Effects, then File > Save As to create the combined `.aep`.
    A valid `.aep` can only be written by After Effects itself,
    so the `.jsx` is the editable source, not a fake `.aep`.
  - A `.mogrt` is not applicable here: the reel is built and
    finished in After Effects, and no Premiere Pro Essential
    Graphics template is needed.
- Name card: "ETHAN CARR" is on screen for the full first 3.00 seconds,
  with "MOTION DESIGN REEL" underneath, so it is easy to read.

## Reel order and timing
| Beat | Time in reel | What happens |
|---|---|---|
| Intro | 0.00-3.00 | Name card: ETHAN CARR - MOTION DESIGN REEL |
| Beat 1 | 3.00-8.00 | RISE - 5.00 s, desert dawn, sun rises, RISE wipes in, tagline card on white |
| Beat 2 | 8.00-12.57 | The Integrity Project - 3.55 s, spike ring grows, wordmark resolves, last frame held 1.00 s |
| Beat 3 | 12.57-22.57 | Animation Basics - 10.00 s, download button: idle arrow, cursor click, progress ring, bright arrow, fireworks |
| Outro | 22.57-24.57 | Thank-you card: ETHAN CARR - Thank you |

Each piece is at least 3 seconds long. The whole reel is a rough draft
of the portfolio reel, as the assignment asks for.

## Palette
The reel does not force one palette over three different pieces. Each
piece keeps its own palette, and the intro and outro cards use the
RISE night navy #0F2439 with sand #F4F1EA text and a sun gold #F2C14E
rule, so the reel opens and closes in the same colours.
- RISE: Night #0F2439 | Dawn #FFB37A | Sun #F2C14E | Sand #F4F1EA | Sage #5A6B3C | Charcoal #2F2F2F
- Integrity: Navy #26348C | Red #C6202C | White #FFFFFF
- Animation Basics: Dark green #0C2319 | Green #102E21 | Gold bright #E8CB9E | Gold dim #5F4E33

## Type
Intro and outro: bold sans, ETHAN CARR in large caps. Inside the
pieces, the type is each piece's own: RISE in bold sans, Integrity
in navy serif, Animation Basics has no words at all - the button
does the talking.

## Principles of animation in the reel
- Staging: one piece at a time, full frame, no picture-in-picture.
  The viewer never has to choose what to watch.
- Timing: the shortest piece (Integrity, 3.55 s) sits in the middle
  between two longer ones, so the reel breathes: dawn, logo, then
  the long 10-second button story. The longest piece comes last,
  so the reel ends on its fireworks, not on a fade.
- Easy Ease: every piece was built with eased keyframes, so cuts
  between pieces are the only hard changes in the reel.
- Anticipation and follow-through: inside RISE (sun dip, cactus
  squash and stretch, title overshoot), inside Integrity (spikes
  grow in a staggered sequence before the text settles), and
  inside Animation Basics (the cursor click is the anticipation
  for the progress ring, and the fireworks are the follow-through
  for the finished download).
- Hold: every piece ends on a still lockup. The Integrity lockup
  only holds for a moment in the uploaded clip, so the reel freezes
  its last frame for 1.00 s so it can actually be read.

## Polish notes - what changed on revisit
- RISE, correction: the uploaded RISE mp4 does not lose its end
  card. It fades to white because that is a transition into its
  tagline end card, "EVERY DAY STARTS UP." on white, which holds
  to the last frame. The 1920 x 1080 preview render from Workshop 07
  ends differently - it holds the title scene (sun, mountains,
  RISE) instead of the tagline. The reel uses the uploaded render
  because it is the piece as submitted, upscaled from 1280 x 720
  to 1920 x 1080. The preview is kept in `02_Assets/` as
  `RISE_polished_1920.mp4` so the two endings are easy to compare.
- Integrity was supplied at 1920 x 1080, 29.82 fps, 3.55 s. The
  reel converts it to 30 fps. Its lockup barely holds, so the
  1.00 s freeze at the end of Beat 2 is a reel-only hold, not a
  change to the piece itself. The source comp in
  `Workshop_06_AfterEffects.aep` is 8.00 s long; the supplied
  render is 3.55 s.
- Animation Basics was supplied square, 900 x 900, 10.00 s. The
  reel does not crop it and does not stretch it: it is shown at
  1080 x 1080, centred, over a blurred copy of itself stretched
  to fill the 1920 x 1080 frame, so the dark green background
  extends to the edges and no part of the ring or the fireworks
  is cut off.
- RISE ends on a white tagline card and Integrity starts on a
  white background, so the cut between them is white-to-white.
  Integrity ends on a white lockup and Animation Basics starts
  on dark green, so that cut is a deliberate contrast change.

## Possible applications / uses
- A portfolio reel on Behance, as the main video on the portfolio
  project page, with each piece also posted as its own project.
- A 25-second intro for a class presentation, a job or internship
  application, or a client meeting - it works silent, so it survives
  muted autoplay.
- A social cutdown: each beat is already a standalone clip, so the
  reel can be split into three short posts without re-editing.
- A lobby or classroom-screen loop - the name card at the start
  makes it clear whose work it is, even on a loop.

## What to check before submitting
1. Watch `Project03_Reel_Carr_Ethan.mp4` all the way through and
   confirm the name card reads, all three pieces play, and the
   outro card is there.
2. In After Effects, run `03_After_Effects/Reel_Assembler.jsx`,
   pick the three source `.aep` files when it asks, open the
   `Reel_Carr_Ethan_24s` comp (not Comp 1), then File > Save As
   `Project03_Reel.aep` into `03_After_Effects/`, and re-zip.
3. Publish the three pieces and the reel on Behance from your ASU
   account (see `Behance/` next to this folder for copy, covers,
   and steps), then paste the Behance link in the submission.
4. Upload the final `.mp4` and the `.aep` with the zip, named
   `Project_03_Carr_Ethan.zip`.
