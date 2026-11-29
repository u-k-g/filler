# Fill head plan

Scope: the hopper, throat and drum that dose 4 cells per half turn. It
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
  in a line, one over each cell of a row. Each holds 180 cm3, a bit more than
  the 165 cm3 cell, because loose mix settles.
- **Cycle:** pockets face up under the hopper and fill. The drum turns half a
  turn, the pockets face down, and the mix falls out into the 4 cells. The
  drum turns back and the pockets fill again.
- **Scraping lip:** the edge of the throat where the full pockets leave. It
  scrapes off whatever is heaped above each pocket, like levelling a
  measuring cup with a knife, so every dose is the same. It is a printed
  strip bolted on through slots, so the gap to the drum can be set by hand.
- **Seal:** a printed TPU strip on the other edge so mix doesn't leak out
  around the drum.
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
| `cav_depth` | 50 | at the cavity centre, leaves a 30 mm core radius |
| `cav_draft` | 5 deg | walls open outward so the mix drops cleanly |
| `cav_vol` | 180 cm3 | target. Measured in CAD: 179.8 cm3 with the floor fillets |
| `web` | 9.5 | `pitch - cav_ax`, the wall between pockets |
| `cap_drive_t` | 10 | drive end cap |
| `cap_idle_t` | 19.5 | idle end cap, `cap_drive_t + web`, because it closes the last open pocket |
| `drum_len` | 283.5 | `cap_drive_t + 4 * pitch + cap_idle_t`, symmetric about the belt centreline |
| `rod_r` | 40 | clamp rods at half the drum radius, 60/180/300 deg from the pocket centreline |
| `lip_gap` | 0.5 | scraping lip to drum, set by hand through slots |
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
| Drum end cap, drive | 1 | PETG or ASA | 10 mm thick. Hex hole, 3 rod holes with 13 mm round counterbores 5.5 deep, so the nut and washer sit below the face and a socket fits. Press-fit hole for a 6 x 3 mm magnet at r = 60, 90 deg from the pocket (home sensor target). |
| Drum end cap, idle | 1 | PETG or ASA | 19.5 mm thick, closes the last pocket. Hex nut pockets hold the rod nuts so they can't turn; tighten from the drive end. |
| Shaft collar | 2 | PA12-CF | 32 mm OD, 10 wide, hex bore. M4 heat-set insert and set screw pressing on a hex flat. One against each end cap, so the drum can't slide along the shaft. Side plates need a recess for them. |
| Jaw coupling | 1 | hubs PA12-CF, spider TPU | Joins the gearbox shaft to the hex shaft. One hub keyed to the gearbox shaft, one hex. The TPU spider takes up small misalignment between gearbox and shaft. |
| Rear seal | 2 | TPU | Printed in two halves, light contact on plain drum surface. |
| Side plate, drive | 1 | PA12-CF or PC-CF | Hex bearing seat, extrusion slots, motor mount bosses, home sensor boss, sensor bracket datum (see interfaces). |
| Side plate, idle | 1 | PA12-CF or PC-CF | Same minus motor. Inner face forms the throat end wall with ~1 mm to the drum end face. |
| Throat front wall | 1 | PETG | Carries the scraping lip. Split at Y = 0 to fit the bed. |
| Throat rear wall | 1 | PETG | Carries the rear seal. Split the same way. |
| Scraping lip | 2 | PETG | Printed in two halves, slotted holes set `lip_gap`. Perlite crushes, so a stiff lip is fine. |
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
- 2 flanged bearings with a 1/2 in hex hole, sealed, one in each side plate.
  The drum hangs between them, so the gearbox only turns it and holds no
  weight.
- 3 x M5 threaded rod, nuts and washers, at half the drum radius (r = 40).
  They clamp the 6 pieces into one drum. Undo the nuts and it comes apart.
  Placed at 60, 180 and 300 deg from the pocket centreline so they miss the
  pockets: the two near the pocket pass about 10 mm below its corners (check
  in CAD once the final cavity size is set).
- Magnet, 6 x 3 mm round, press fit. A small magnet gives a sharper home
  position than the 20 x 10 x 2 bar.
- Delrin sheet, 2 mm, for the hopper walls, 60 deg or steeper.
- Screws: M5 for the extrusion, M3/M4 for printed parts, with heat-set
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

- Drum reciprocates: fill position (cavities up), half turn to dump, half turn
  back. Only the front lip ever sees a cavity opening, so the rear side seals
  against plain drum surface.
- Half a turn in about 1 s is 30 rpm at the drum, 300 rpm at the motor.
- Later option, not v1: a segment with two opposed cavity rows dumps every
  half turn in one direction. The segmented drum keeps this a reprint.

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

```
modules/
  fill-head/
    fill-head.json          subassembly, links the parts below
    drum.json               subassembly: segments, end caps, hex shaft, M5 rods, collars
    drum-segment.json
    drum-cap-drive.json
    drum-cap-idle.json
    shaft-collar.json
    jaw-coupling.json
    side-plate-drive.json
    side-plate-idle.json
    throat-front.json
    throat-rear.json
    scraping-lip.json
    dump-funnel.json
    catch-tray.json
    hopper-corner.json
    motor-mount.json
  purchased/                envelope proxies from datasheets, mounting features only
    nema23-pg10.json
    hex-shaft.json
    hex-flange-bearing.json
    m5-rod.json
    extrusion-2020.json
    hall-sensor.json
  test-stand/
    test-stand.json         2020 base and posts, a tray placed by hand against a stop
filler.json                 root assembly, links module subassemblies
```

Shared numbers (`pitch`, `drum_d`, `drum_len`, ...) live in one parameter
file imported into each part, so the segment, end caps, side plates and
throat agree. `scripts/check.nu` can later compare each part's parameters
against it.

## CAD order

1. Parameter file and the purchased proxies.
2. Drum segment. Check cavity volume with `measure` against 180 cm3.
3. End caps, collars, coupling, drum subassembly on the hex shaft and rods.
4. Side plates with bearing seats and the extrusion interface.
5. Throat walls, scraping lip, rear seal.
6. Funnels and catch tray.
7. Hopper.
8. Fill head assembly with a revolute drum joint. Motion study 0 to 180 deg,
   interference check of drum against lip and funnels.
9. Test stand.

## Test before the full head

Print one drum segment and a short throat with one scraping lip and turn it
by hand over a single cell with the real mix. It answers:

- Does gravity fill the pocket every time?
- Dose repeatability: weigh 10 doses with the hopper full and 10 near empty.
  Sets `cav_vol`.

## Decided

- **Print volume 256 x 256 x 256 mm.**
  - Fits in one piece: drum segments (160 x 63.5), end caps, funnels, scraping
    lip halves, motor mount.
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
  - Coir fibres can drag in the lip gap. Keep the lip edge square and the
    gap at 0.5 mm.
  - Wear is not designed for. Nothing is sized as a wear part.
  - Dose depends on how packed the coir is, which depends on how full the
    hopper is.
- **Drive: NEMA23 with 10:1 gearbox.** Not measured or revisited.
- **Hopper: 2 trays, about 11 L.**
