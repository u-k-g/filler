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
| `hop_h` | 196 | hopper height above the throat; 60 deg long walls, vertical end walls, 11 L |

Each segment is one 9.5 mm web plus one 54 mm pocket that is open on one
face. The next segment's web closes it, and the idle end cap closes the
last one. Printed web-face down, the pocket opens upward, so nothing
bridges and no supports are needed. All shared numbers live in
`parameters.json` at the repo root.

## Parts

Assembly: `modules/fill-head/fill-head.json`, linked from `filler.json`.
Interference check: nothing overlaps except the TPU seal flap pressing
0.5 mm into the drum, as designed.

### Printed

| Part | Qty | Material | Notes |
| --- | --- | --- | --- |
| Drum segment | 4 | PETG or ASA | One 210 cm3 pocket each, open on one face. Hex hole, 3 rod holes at r = 55. Prints web-face down, no supports. |
| Drum end cap, drive | 1 | PETG or ASA | 10 mm. Rod nuts sit in 13 mm counterbores. 6 x 3 mm magnet pocket at r = 60, 90 deg from the pocket. 18 mm ring bears on the bearing inner ring. |
| Drum end cap, idle | 1 | PETG or ASA | 19.5 mm, closes the last pocket. Hex pockets hold the rod nuts. Same 18 mm ring. |
| Side plate | 2 | PA12-CF or PC-CF | Same part both sides, the far one turned 180 deg. Bearing from the inside, flange flush. Grooves for the throat walls. Counterbored M5 holes for the 4 cross members and for frame posts. 4 M5 inserts for the motor mount. Hall sensor hole. |
| Throat wall | 2 | PETG | Same part front and rear. Sits in the plate grooves. 4 M3 inserts for the lip or seal. A sloped ledge on top carries the hopper's long panel, with 3 M3 inserts. 291 mm long: print diagonally. |
| Scraping lip | 1 | PETG | Front wall. Edge 0.5 mm off the drum, 4 slotted holes to set the gap. 285 mm: print diagonally. |
| Rear seal | 1 | TPU | Rear wall. Thin flap leans with the drum and presses 0.5 mm into it. 4 slotted holes. 285 mm: print diagonally. |
| Motor mount | 1 | PA12-CF | 106 x 106 front plate holds the gearbox (centring boss hole, 4 M5 inserts), 4 legs bolt to the drive side plate with M5 x 75. Room inside for the coupling. |
| Coupling hub, hex | 1 | PA12-CF | 40 mm, 3 jaws. Hex bore on the drum shaft, M3 set screw on a flat. Holds the shaft endwise against the gearbox. |
| Coupling hub, keyed | 1 | PA12-CF | 40 mm, 3 jaws. 14 mm bore with 5 mm keyway on the gearbox shaft, M3 set screw on the key. |
| Coupling spider | 1 | TPU | 6 arms between the jaws; takes up small misalignment. |
| Dump funnel | 4 | PETG | One per cell. Integrated 3 mm curved front shroud wraps 2 mm off the drum all the way up to the scraping lip/throat wall so mix stays in the pockets until the drop. 50 x 50 outlet 30 mm below the drum, walls 72 deg. Two tabs bolt to the lower cross members with T-nuts. |
| Hopper corner | 4 | PETG | 196 mm angle along each sloped corner, 6 M3 inserts. Same part at all 4 corners. |

### Cut from sheet

| Part | Qty | Material | Size |
| --- | --- | --- | --- |
| Hopper long panel | 2 | 2 mm Delrin (POM) | 289.5 x 226.3 rectangle, sloped 60 deg. Bottom edge sits on the throat wall, outer face on its ledge. |
| Hopper end panel | 2 | 2 mm Delrin (POM) | Trapezoid 84 mm bottom, 310.3 mm top, 196 mm tall. Stands on the side plate top. |

Drill 3.4 mm holes to match the inserts when fitting the panels.

### Off-the-shelf parts and hardware

| Item | Qty | Use |
| --- | --- | --- |
| StepperOnline 23HS22-2904S-MG10 (NEMA23, 10:1 MG planetary, 14 mm keyed shaft) | 1 | Drum drive |
| Stepper driver, DM542T or similar | 1 | Drives the motor |
| Power supply, 36 V, 5 A or more | 1 | Motor |
| Hall sensor, A3144 (TO-92) + 10 kΩ pull-up | 1 | Drum home, glued into the drive side plate |
| Magnet, 6 x 3 mm N52 | 1 | Drive end cap |
| 1/2 in steel hex shaft, 345 mm | 1 | Drum axle |
| Flanged bearing, 1/2 in hex bore, 1.125 in OD, 0.3125 in wide, sealed | 2 | Side plates |
| 2020 V-slot, 285.5 mm | 4 | Cross members |
| M5 threaded rod, 282.5 mm | 3 | Drum clamp rods (one 1 m length) |
| Delrin (POM) sheet, 2 mm, 600 x 500 | 1 | Hopper panels |
| M5 x 25 socket head | 8 | Side plates into the cross member ends (tap the ends M5) |
| M5 x 75 socket head | 4 | Motor mount legs into the side plate |
| M5 x 16 socket head | 4 | Gearbox flange into the motor mount |
| M5 x 8 socket head | 8 | Funnel tabs (longer bottoms out in the V-slot) |
| M5 drop-in T-nut for V-slot | 8 | Funnel tabs |
| M5 heat-set insert (6.4 mm hole) | 8 | Side plate (4), motor mount (4) |
| M5 nut | 6 | Drum rods |
| M5 washer | 3 | Drum rods, drive end |
| M3 heat-set insert, short (4 mm hole, ~4 mm long) | 40 | Throat walls (8 lip/seal, 6 hopper), hopper corners (24), coupling hubs (2) |
| M3 x 8 button head | 38 | Lip and seal (8), hopper panels (30) |
| M3 washer | 8 | Lip and seal slots |
| M3 x 14 set screw, cup point | 1 | Hex coupling hub |
| M3 x 12 set screw, cup point | 1 | Keyed coupling hub |

Controller and wiring (Raspberry Pi Pico 2 H, screw-terminal breakout, WAGO
221 buses, buttons) are in `docs/electronics.md`. Tools: M5 tap, soldering iron
for the inserts, feeler gauge for the lip gap.

Checks on arrival:

- Gearbox flange thickness (modelled 8 mm) sets the M5 x 16 length.
- Bearing inner ring diameter must be at least `hub_d` (18 mm), or the
  end-cap ring rubs the bearing seal.
- The gearbox is rated 10 Nm output.

## Motion

- One direction only, one full turn per row. The top of the drum moves toward
  the front (+X) wall. Pockets leave the hopper under the scraping lip, dump at
  the bottom through the funnels, and return under the TPU seal. The drum
  stops with pockets up (home, checked by the hall sensor) while the belt moves
  to the next row.
- One turn in about 2 s is 30 rpm at the drum, 300 rpm at the motor.
- The drum sits between the bearings' inner rings with 0.4 mm end play. The
  shaft is held endwise by the hex coupling hub, whose partner hub is fixed on
  the gearbox shaft.

## Layout along the shaft (drive side, Y)

| Y (mm) | What |
| --- | --- |
| -142.75 | side plate inner face, bearing flange face |
| -164.75 | side plate outer face, motor mount legs |
| -165.75 to -185.75 | hex coupling hub base; shaft ends at -185 |
| -185.75 to -199.75 | jaws and spider |
| -199.75 to -219.75 | keyed coupling hub base |
| -225.25 to -237.25 | motor mount front plate |
| -237.25 | gearbox flange face |
| -346.25 | back of the motor |

## Interfaces

These go into `docs/interfaces.md` when the belt module starts.

- Fill head to belt frame: side plates bolt to vertical 2020 posts by T-nuts
  (holes at x = ±70). Height is free until `rim_to_axis` is known; the funnel
  outlets sit 110 mm below the drum axis, `funnel_clear` above the cell rims.
- Gap sensors: their brackets bolt to the side plates, 31.75 mm upstream of
  the drum axis, with ±5 mm slots.
- Spill: a catch tray around the funnels belongs to the belt module.

## Repo layout

```
parameters.json               shared numbers, imported into every part
filler.json                   root assembly; links fill-head.json (origin on the drum axis until the belt exists)
modules/
  fill-head/
    fill-head.json            the whole subsystem
    drum.json                 4 segments, end caps, 3 M5 rods
    drum-segment.json
    drum-cap-drive.json
    drum-cap-idle.json
    side-plate.json
    throat-wall.json
    scraping-lip.json
    rear-seal.json
    motor-mount.json
    coupling-hub-hex.json
    coupling-hub-keyed.json
    coupling-spider.json
    dump-funnel.json
    hopper-corner.json
    hopper-panel-long.json    cut from Delrin
    hopper-panel-end.json     cut from Delrin
  off-the-shelf/              one design per bought part; cut lengths as configurations
    vslot-2020.json           OpenBuilds V-slot 20x20 (from their DXF); L285.5
    hex-shaft.json            L345
    m5-threaded-rod.json      L282.5
    hex-flange-bearing.json
    nema23-hg10.json          StepperOnline 23HS22-2804S-HG10, from its datasheet
```

Assemblies are saved links-only; SolidCraft asks to load each linked folder
when one opens.

## Decided

- **Print volume 256 x 256 x 256 mm.** Everything fits; the throat walls, lip
  and seal print diagonally.
- **Mix: 70:30 coconut coir and perlite, dry.**
  - Coir arches over openings. No rake: hopper long walls at 60 deg and the
    throat never narrows going down.
  - Dry mix doesn't cling; the 5 deg pocket draft stays anyway.
  - Dry coir is dusty: both bearings are sealed.
  - Wear is not designed for.
- **Drive: NEMA23 with 10:1 gearbox.**
- **Hopper: 11 L, Delrin panels.** Long walls 60 deg, end walls vertical.
- **No test rig.** The full head is the first build.
- **Hardware sizes: M5 and M3 only.**
