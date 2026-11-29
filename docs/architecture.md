# Pot filler

- Goal: a stack of empty 1020 trays with 32-cell 2.5 inch inserts in, the same
  assemblies filled with dirt out. No strike, no dibble, no watering.
- Unit is the assembled tray plus insert. Grip the outer tray rim, never the
  insert, which is thin and deforms under a stack.
- Tray 260 x 533 mm, 4 cells across and 8 along, pitch 63.5 mm, travel 444 mm.
  Cell about 57 mm deep and 165 cm3, so 5.3 L of dirt per tray.
- Tray magazine: stack of assemblies above the belt, two pairs of arms one tray
  pitch apart. Lower pair opens and drops one tray, upper pair holds the stack,
  then the stack lowers one pitch. Arms under the tray rim, one each side.
- Magazine drive: both pairs spring-closed and cam-opened from two cams on one
  shaft, lobes about 180 degrees apart. One revolution is one tray.
- Belt: unidirectional, side guides, runs until a sensor says stop. Never
  commanded a fixed distance, because a tray can shift on the belt.
- Sensors: two laser diffuse sensors with background suppression, one each side
  of the belt, looking sideways at the cells below the outer tray rim. Aim low
  on the cells, where the taper opens the gap to 10-20 mm instead of the 2-3 mm
  at the rim. Tilt 10-15 degrees off square to the wall to dodge gloss.
- Sensor offset: gap edge to row centre is half a pitch, 31.75 mm, so mount
  them that far upstream of the drum. Trigger point is the alignment point.
  Two sensors at the same travel position give skew as a time difference.
- Fill head: trough hopper, steep throat, a drum fed by gravity alone.
  Drum has 4 cavities at the column pitch, 210 cm3 each, about 27 percent
  over the 165 cm3 cell. Turns one way only; one turn dumps 4 cells. Trough lip scrapes
  flush where the pockets leave, a TPU seal where they return.
- Drum size: the cavity is about 60 x 62 x 50 mm, forcing roughly 160 mm
  diameter. Shearing four cavities needs a few Nm, so about 10:1 reduction.
- Spill: the cells stand proud of the shallow tray rim, so spill lands on the
  belt, not in the tray. Add a catch tray around the drum.
- Cycle: cam drops a tray. Belt runs until a sensor sees a gap. Stop. Drum
  dumps four cells. Run to the next gap. Eight times. Tray leaves.
- Rejected: sliding-hole dosing, filling loose pots first, 32 fixed heads, a
  hall flag, downward-looking sensors, upstream sensor plus a commanded move.
- Measure before cutting: overall assembly height and how far two assemblies
  nest, which set the magazine arm spacing and the tray pitch.

## Modules

| Module | Status | Plan |
| --- | --- | --- |
| Fill head | CAD done, not built | [fill-head.md](fill-head.md) |
| Belt and sensors | not started | |
| Tray magazine | not started | |
