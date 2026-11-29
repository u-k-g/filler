# Fill head plan

Scope: the hopper, throat and drum that dose 4 cells per drum turn. It
assumes a row of cells is already centred under the drum. Belt, sensors and
magazine come later and mount to interfaces defined here.

## How it works

Side view, looking along the drum. The belt runs left to right underneath.

```
     \                  /
      \     hopper     /     dirt waits here
       \              /
        \            /
         |  throat  |        opening above the drum, sides straight down
    lip  |___    ___|  seal
         /   [  ]   \        drum, with a pocket [ ] facing up
        |     ()     |       () shaft
         \          /
          \________/
           \      /          funnel
            \    /
        ____|    |____       one cell of the tray
```

- **Drum:** a plastic cylinder 160 mm across and 283.5 mm long, lying across the
  belt. It turns on a steel shaft through its middle.
- **Pocket (cavity):** a scoop-shaped hole in the drum's surface. There are 4
  in a line, one over each cell of a row. Each holds 210 cm3, about 27% more
  than the 165 cm3 cell, because loose mix settles.
- **Cycle:** the drum turns one way only, one full turn per row. Pockets
  face up under the hopper and fill, turn down past the front wall, face down
  and drop the mix into the 4 cells, then come back up past the rear wall
  into the hopper. The drum stops with the pockets up while the belt moves.
- **Scraping lip:** a stiff PETG strip on the front wall, the side the
  pockets leave toward. Its edge sits 0.5 mm off the drum, set by hand
  through slotted holes. As a full pocket turns away under it, it scrapes off
  whatever is heaped above the pocket, like levelling a measuring cup with a
  knife, so every dose is the same.
- **Rear seal:** a TPU strip on the rear wall, the side the empty pockets come
  back in from. A thin flap leans the way the drum surface moves and presses
  0.5 mm into it, so mix can't leak out, and the edge of a returning pocket
  slides under the flap instead of catching it.
- **Throat:** the opening between hopper and drum. Its sides go straight down
  or widen slightly toward the drum, never narrow, so coir can't wedge and
  form an arch over the pockets. Gravity alone feeds the pockets.
- **Funnels:** guide the falling mix into each cell.

## Datums and frame

- X along belt travel, downstream positive. Y across the belt. Z up.
- Origin: drum axis at Y = 0 (belt centreline). The fill head is drawn with
  its drum axis at the origin; the machine assembly places it.
- Drum axis height above the cell rims is a parameter (`rim_to_axis`), set
  once the tray assembly height is measured. The head slides on vertical
  extrusions, so the unknown height does not block CAD or the first build.
- Cavity centres sit at Y = ±31.75 and ±95.25 (column pitch 63.5).

## Starting numbers

| Parameter | Value | Note |
| --- | --- | --- |
| `pitch` | 63.5 | cell pitch, both directions |
| `drum_d` | 160 | |
| `cav_ax` | 54 | cavity width along Y. Leaves a 9.5 mm web between cavities and lands inside the ~60 mm cell opening |
| `cav_w` | 67 | pocket width at its floor, along X. Walls flare at the draft angle, ~74 mm at the drum surface |
| `cav_depth` | 57.5 | at the cavity centre, floor at r = 22.5; deepened rather than widened so the opening (~75 mm) still fits the 84 mm throat |
| `cav_draft` | 5 deg | walls open outward so the mix drops cleanly |
| `cav_vol` | 210 cm3 | target. Measured in CAD: 210.1 cm3 with the floor fillets |
| `web` | 9.5 | `pitch - cav_ax`, the wall between pockets |
| `cap_drive_t` | 10 | drive end cap |
| `cap_idle_t` | 19.5 | idle end cap, `cap_drive_t + web`, because it closes the last open pocket |
| `drum_len` | 283.5 | `cap_drive_t + 4 * pitch + cap_idle_t`, symmetric about the belt centreline |
| `rod_r` | 55 | clamp rods at 60/180/300 deg from the pocket centreline (`rod_a0`, `rod_span`). Moved out from 40 so the two near the pocket clear the 57.5 mm deep pocket by ~11 mm; 22 mm of plastic outside them |
| `lip_gap` | 0.5 | scraping lip edge to drum, set by hand through slots |
| `funnel_clear` | 10 | funnel outlet above cell rim; must clear the overfill heap or the funnel becomes a strike |

Each segment is one 9.5 mm web plus one 54 mm pocket that is open on one
face. The next segment's web closes it, and the idle end cap closes the
last one. Printed web-face down, the pocket opens upward, so nothing
bridges and no supports are needed. All shared numbers live in
`parameters.json` at the repo root.

## Parts

### Printed

| Part | Qty | Material | Notes |
| --- | --- | --- | --- |
| Drum segment | 4 | PETG or ASA | One cavity each, 63.5 wide, pocket open on one face. 1/2 in hex hole in the centre, 3 holes for the M5 rods. Prints web-face down, no supports. ~1.08 L solid volume. Comes apart: swap one segment to retune volume or try a new cavity shape. |
| Drum end cap, drive | 1 | PETG or ASA | 10 mm thick. Hex hole, 3 rod holes with 13 mm round counterbores 5.5 deep, so the nut and washer sit below the face and a socket fits. Press-fit hole for a 6 x 3 mm magnet at r = 60, 90 deg from the pocket (home sensor target). 18 mm raised ring, 0.8 mm tall, around the hex hole on the outer face: it bears on the bearing's inner ring. |
| Drum end cap, idle | 1 | PETG or ASA | 19.5 mm thick, closes the last pocket. Hex nut pockets hold the rod nuts so they can't turn; tighten from the drive end. Same 18 mm ring as the drive cap. |
| Jaw coupling | 1 | hubs PA12-CF, spider TPU | Joins the gearbox shaft to the hex shaft. One hub keyed to the gearbox shaft, one hex. The TPU spider takes up small misalignment between gearbox and shaft. |
| Side plate | 2 | PA12-CF or PC-CF | One design for both sides; the far side is the same part turned 180 deg about Z. 200 x 215 x 22. Flat inner face 1 mm from the drum end, which also forms the throat end wall. Press-fit bearing bore from the inside, with a 1.6 mm recess so the bearing flange sits flush with the inner face and the plate holds the bearing against outward push, 3 mm grooves that hold the throat walls, 4 counterbored M5 holes for the 2020 cross members, 4 counterbored M5 holes for a vertical 2020 post, 8 mm hall sensor hole 1.5 mm behind the inner face (unused on the far side). |
| Throat wall | 2 | PETG | 6 mm thick, x = 42..48 either side of the drum axis, z = 72..115. Ends sit in the side plate grooves. Two M3 heat-set inserts for the lip or seal. The rear wall is the same part turned 180 deg. Full-length walls split at Y = 0 to fit the bed. |
| Scraping lip | 1 | PETG | Front wall. 3 mm strip, bottom edge an arc at drum radius + 0.5 mm, vertical slots (±4 mm) to set `lip_gap`. Perlite crushes, so a stiff lip is fine. |
| Rear seal | 1 | TPU | Rear wall. One continuous profile: the 3 mm slotted mounting strip runs straight into a 1.2 mm flap angled 60 deg from horizontal, both flap faces carrying on from the strip's corners, leaning the way the drum surface moves, pressing 0.5 mm into the drum. Its tip rests at the pocket's rear edge when the drum is home. |
| Hopper (test rig) | 1 | PETG | 1.5 L, 60 deg walls, 181 x 192 x 90. Skirt drops 10 mm inside the throat to locate it. The full head uses Delrin walls instead. |
| Crank (test rig) | 1 | PETG | 90 mm arm, hex hub with an M3 × 10 set screw. Sits outboard of the drive bearing. |
| Dump funnel | 4 | PETG | Top follows the drum radius with 2 mm clearance, outlet ~50 x 50, walls 60 deg or steeper. One per cell so a bad one reprints alone. |
| Catch tray | 1-2 | PETG | Around the funnels, sheds to one side. |
| Hopper corner brackets | 8 | PETG | Clamp the Delrin walls to the extrusion frame. |
| Motor mount | 1 | PA12-CF | Holds the gearbox outboard of the drive side plate, with room for the coupling between. |

### Bought

Non-electronic parts: square aluminum extrusion, carbon fibre rods and tubes,
metric hardware, bearings, Delrin sheet, and the hex shaft.

- 2020 square extrusion: 2 cross members tying the side plates, plus the
  test stand. M5 T-nuts. Loads are small (drum ~3 kg, full hopper of dry mix
  ~1.5 kg).
- 1/2 in (12.7 mm) steel hex shaft, ~340 mm. The only inch part: it's the
  size that bearings with a hex hole are sold for. It runs through the centre
  of every drum piece. The motor turns the shaft, and the hex hole makes every
  piece turn with it.
- 2 flanged bearings with a 1/2 in hex hole, sealed, one in each side plate,
  flange on the inside. The drum's end-cap rings bear on the bearings' inner
  rings, so the drum is trapped between the bearings with 0.4 mm total play
  and no collars.
  The drum hangs between them, so the gearbox only turns it and holds no
  weight.
- 3 x M5 threaded rod, nuts and washers, on a 55 mm radius.
  They clamp the 6 pieces into one drum. Undo the nuts and it comes apart.
  Placed at 60, 180 and 300 deg from the pocket centreline. At r = 40 the
  deeper 210 cm3 pocket would have left 2 mm of wall, so the radius went out
  to 55: the two upper rods sit beside the pocket wall with ~11 mm between.
- Magnet, 6 x 3 mm round, press fit. A small magnet gives a sharper home
  position than the 20 x 10 x 2 bar.
- Delrin sheet, 2 mm, for the hopper walls, 60 deg or steeper.
- Screws: only M5 and M3 sizes: M5 for the extrusion, spacers and drum rods, M3 for crank, lip and seal, with heat-set
  inserts where a printed part takes a screw more than once. Plain
  zinc-plated, since the mix is dry.

### Electronic

- NEMA23 stepper with a 10:1 planetary gearbox, bought as one unit. Fixed,
  not tested. ~1.2 Nm usable x 10 x 0.9 gives ~11 Nm at the drum.
- Stepper driver and 24-48 V power supply (outside the CAD).
- Hall effect sensor for drum home, facing a magnet in the drive end cap. It
  also confirms the drum reached the fill position every cycle, which catches
  missed steps. (Not the rejected hall flag, which was for tray position.)

## Motion

- One direction only, one full turn per row. The top of the drum moves toward
  the front (+X) wall. Pockets leave the hopper under the scraping lip, dump at
  the bottom, and return under the TPU seal. The drum stops with pockets up
  (home, checked by the hall sensor) while the belt moves to the next row.
- One turn in about 2 s is 30 rpm at the drum, 300 rpm at the motor.
- Later option, not v1: a segment with two opposed pocket rows dumps every
  half turn. It needs the rod at 180 deg moved and a shallower pocket, since the rod sits where the second
  pocket would go.

## Interfaces

These go into `docs/interfaces.md` when the belt module starts.

- Fill head to belt frame: side plates bolt to vertical 2020 posts by T-nuts.
  Height is free until `rim_to_axis` is known.
- Gap sensors: their brackets bolt to the side plates, 31.75 mm upstream of
  the drum axis, with ±5 mm slots. Tying them to the part that holds the drum
  bearings keeps the half-pitch offset in one part instead of a stack-up
  through the frame.
- Catch tray drains outside the belt width.

## Repo layout

Built so far is marked with *.

```
parameters.json             * shared numbers, imported into every part
modules/
  fill-head/
    drum.json               * subassembly: 4 segments, end caps, 3 M5 rods
    drum-segment.json       *
    drum-cap-drive.json     *
    drum-cap-idle.json      *
    side-plate.json         * used on both sides
    fill-head.json          * drum, side plates, bearings, 360 mm shaft, 4 x 285.5 mm V-slot; throat, hopper, motor and funnels still to add
    throat-wall-*.json      full-length halves
    jaw-coupling.json
    dump-funnel.json
    catch-tray.json
    hopper-corner.json
    motor-mount.json
  off-the-shelf/            everything bought; one design per part, cut lengths as configurations
    vslot-2020.json         * OpenBuilds V-slot 20x20 profile (from their DXF); L285.5
    hex-shaft.json          * 1/2 in steel hex; L360
    m5-threaded-rod.json    * L92 (test rig), L282.5
    hex-flange-bearing.json *
    nema23-pg10.json
  test-rig/
    test-rig.json           * assembly: one segment, both caps, plates, throat, hopper, crank, 2020 stand
    cross-spacer.json       * printed stand-in for the 95 mm cross members, M5 heat-set inserts both ends
    throat-wall.json        * 95 mm span
    scraping-lip.json       *
    rear-seal.json          *
    hopper.json             *
    crank.json              *
filler.json                 * root assembly of the whole machine; links fill-head.json (origin on the drum axis until the belt exists)
```

A new cut length is a new configuration row on the off-the-shelf part
(`config.row`), picked with `configuration` when the part is inserted.

Shared numbers (`pitch`, `drum_d`, `drum_len`, ...) live in one parameter
file imported into each part, so the segment, end caps, side plates and
throat agree. `scripts/check.nu` can later compare each part's parameters
against it.

## Test rig

`modules/test-rig/test-rig.json`. One drum segment between the two end caps,
on the real side plates. Bought parts use only lengths the real machine
needs, so nothing is cut just for the rig:

- The plates are tied by four printed cross spacers (20 x 20 x 95, M5
  heat-set inserts at both ends), since a 95 mm extrusion would be a
  test-only cut.
- Each side plate bolts to a vertical 2020 V-slot post on a 2020 foot, both
  285.5 mm, the same length as the fill head's cross members. Post tops sit
  60 mm above the drum axis; the drum bottom is 165 mm above the table, room
  for a cup on a kitchen scale.
- The shaft is the real 360 mm one; it sticks out 180 mm past the far
  bearing.
- The exception is the M5 rod: 3 x 92 mm, cut from the same stock as the
  real 282.5 mm rods (about 1.1 m total, so more than one 1 m length).

Interference check: nothing overlaps except the TPU seal flap pressing
0.5 mm into the drum, as designed. The drum envelope is a plain 160 mm
cylinder and the scraping lip sits at 80.5 mm, so a full turn clears.

It answers:

- Does gravity fill the pocket every time?
- Dose repeatability: weigh 10 doses with the hopper full and 10 near empty.
  Sets `cav_vol`.

Print list: 1 drum segment, 1 drive end cap, 1 idle end cap,
2 side plates, 2 throat walls, 1 scraping lip, 1 rear seal (TPU),
1 hopper, 1 crank, 4 cross spacers.

Buy list:

- 1/2 in hex shaft, 360 mm (the real fill head shaft)
- 2 flanged bearings, 1/2 in hex bore, 1.125 in OD, sealed
- M5 threaded rod (3 x 92 mm for the rig, 3 x 282.5 mm later), nuts, washers
- 2020 V-slot: 4 x 285.5 mm (2 posts, 2 feet; later the fill head cross
  members), M5 T-nuts and screws, corner brackets or access holes for the
  post-to-foot joints
- M5 heat-set inserts (cross spacers)
- 1 M3 × 10 set screw, cup point (crank)
- 5 short M3 heat-set inserts, 4 mm hole (4 in the throat walls, 1 crank) and 4 M3 × 8 screws with washers (lip, seal)
- 6 x 3 mm magnet (for later, the hall sensor is not needed for the hand test)

## Full head CAD, after the test

1. Pocket size from the test (`cav_w`), then rebuild `drum.json`.
2. Full-length throat walls, scraping lip and seal, split at Y = 0.
3. Gearbox choice, then motor mount and jaw coupling.
4. Funnels and catch tray, once the tray height is measured.
5. Hopper with Delrin walls and printed corners.
6. `fill-head.json` assembly and interference check.

## Decided

- **Print volume 256 x 256 x 256 mm.**
  - Fits in one piece: drum segments (160 x 63.5), end caps, funnels, scraping
    motor mount.
  - Split at Y = 0 with a bolted joint: throat front and rear walls (~285 mm),
    catch tray.
  - Side plates must stay under 250 x 250. They carry only a hex bearing, the throat ends and the funnel mounts. The hopper sits on
    its own extrusion frame above.
- **Mix: 70:30 coconut coir and perlite, dry.**
  - Coir is light and fibrous and can arch over openings. No rake for now:
    hopper walls stay at 60 deg or steeper and the throat never narrows.
    The hand-crank test shows whether gravity fills every pocket.
  - Dry mix doesn't cling, so the pocket empties by gravity. The 5 deg draft
    stays because it costs nothing.
  - Dry coir is dusty. Both bearings are sealed.
  - Coir fibres can drag in the wall gaps. Keep the wall edges square and the
    gap at 0.5 mm.
  - Wear is not designed for. Nothing is sized as a wear part.
  - Dose depends on how packed the coir is, which depends on how full the
    hopper is.
- **Drive: NEMA23 with 10:1 gearbox.** Not measured or revisited.
- **Hopper: 2 trays, about 11 L.**
