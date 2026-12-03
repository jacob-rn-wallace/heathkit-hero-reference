# Methods

## Stated values
Taken directly from the cited Heathkit manual page or catalogue part list (printed page numbers). Inch values are as printed; millimetres are inch x 25.4 exactly. Where two manuals disagree, both rows are published and marked as a conflict. Part-list sizes are nominal sizes of Heath part numbers, not measurements of installed parts.

## Board outlines from the X-ray drawings
The manual set includes component-side X-ray drawings of the printed-circuit boards. Each drawing is a printed picture whose scale is unknown, so the scale is taken from a feature of known size on the same drawing: the 0.100 in lead pitch of through-hole DIP integrated circuits (package standard; a manufacturer datasheet gives pitch 0.100 in and row spacing 0.300 in).
1. Several ICs on each board have their pad centres marked by hand; a per-IC fit gives pixels per inch along and across the rows.
2. The median along-row scale is applied to the board outline, marked as the centre of the thin black outline stroke (the drawings carry a heavier shadow stroke on the right and bottom, which is ignored).
3. The spread between ICs on one board (0.2 to 1 % on most boards; one IC on the display drawing is 2.7 % off, and a fold crease lowers one reading on the main drive drawing) is the main uncertainty. Differences between the black outline layer and the grey copper layer have not been excluded below about 1 %.
All results are tier C. Photographs also show boards with later part numbers (for example 85-2815-1, 85-2790-1 and 85-2874-1) from other units. Comparing feature positions as fractions of the board shows that the later-numbered arm drive and sense boards have the same layout as the drawings (about 1 mm rms, the same as a photograph of the drawing's own revision), while the later-numbered main drive board (85-2790-1) has a different component layout (15 mm rms against 1.2 mm for the control). Photographs of the later main drive board are not used to check these sizes.

## Speech board
The speech board has no X-ray drawing. Its outline is taken from two photographs of a unit, twice: once through the plane of the neighbouring sense board (scale from that board's X-ray size), which gives an upper bound because the speech board stands nearer the camera; once from the 0.100 in lead pitch of its own two ICs, which gives a lower bound because the lead tips stand a little above the board. The published value is the middle of the two (about 101 x 63 mm, +-2 %).

## Mounting holes
The mounting holes of each board are marked by hand on the X-ray drawing (the larger plain holes near the corners and edges, not IC pads or connector pins) together with the four outline corners, and converted to millimetres with the same IC-pitch scale as the outline. The distance of each hole from the nearest edge is nearly constant (mean 0.233 in = 5.9 mm, standard deviation 0.5 mm over 38 values on ten boards, with the sonar receive board about 0.20 in and the others near 6 mm), which is published as a design rule. Re-marking the outline corners reproduces the earlier outlines to about 0.01 in, with occasional differences of up to 0.03 in, so hole coordinates carry about 0.7 mm of marking noise.

## Checks
- One face-on photograph of an open chassis with the arm drive and main drive boards side by side agrees with the ratio of their X-ray sizes to within 1 % (0.998 +- 0.010).
- Overall height and diameter are stated maxima from the manual and are held out of every fit.

## Head plate from photographs
The display board's X-ray outline and key grid (scaled as above) serve as the metric reference in ordinary photographs of open units. For each photograph the camera position and focal length are solved from the marked board corners and the 17 key tops (the key tops stand above the board by an unknown height that is found as the value with the lowest solve error). The head plate outline is then marked as ten straight edges in each photograph, fitted as lines in the plate plane, and the vertices are the intersections of adjacent lines. 21 photographs were used; leaving out any one photograph moves the extents by 1 to 2 mm. The limits are the reference scale (1.5 to 2 %), the camera model (no per-camera lens distortion; a trial common radial coefficient of +-0.10 changes the extents by under 1.5 % and the tilt by under 1 degree), the key height, and the plate's identity, which is assumed from appearance.

The plate corners are only slightly rounded (radius about 4 to 7 mm); refitting each edge without the clicks near its ends changed the extents and area by under 2 mm, so rounding does not affect the published vertices.

An independent 3D model of the head agrees to 2 to 3 % in extents and area, but its two end corners lie about 25 mm farther apart than ours; that disagreement is consistent photograph by photograph in both sets (each agrees with itself within about 2 degrees on the end-edge directions; the two differ by about 12 degrees), so it is a real difference between that model and the plate in our photographs, with an unknown cause, and how the model was dimensioned is not known, so it is a cross-check and not a measurement.

## What is not published yet
Several smaller boards and the arm have no independent check yet.

## Uncertainty
Uncertainty is our estimate of the likely error at 1:1, not a published tolerance. Each row says what it rests on.
