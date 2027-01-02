# Kualoa Signs — Asset Studio

JP East Dock concept sign, built standalone before placing signs in KDLP.

## Exact proportions

- Overall: **2'-0" wide × 7'-0" high**
- Map assembly: **2'-5" high**; dark-green ranch map traced from Andy's uploaded map, **no yellow road lines**, white outline
- Icon disc: 15" diameter, overlapping the map like the concept
- Plaque: **18" wide**, editable text (default **East Dock**)
- Arrow octagon: **12" × 12"**, 8 directions or none
- Post: **4" wide**

## Variants

- **JP1** — brown wood plaque, orange lettering, white octagon, black left arrow
- **Alternate color wayfarer** — blue plaque, white lettering, slate octagon, white right arrow

Icon variants: ship, horse, UTV, e-bike, zipline, movie, grown/leaf, fishpond, photo, bus.
Drag orbit, pinch/scroll zoom, ranch / studio / night scenes, spin, front view.
Export **PNG**, **SVG** (240×840 units = 24"×84" at 0.1" per unit), or **GLB** (sign group only, feet units, for KDLP / Three.js).

Live: https://sabertoothlyon.github.io/kualoa-signs/

## Sign types (one studio page)

Switch in the panel, or deep-link: `?sign=map`, `?sign=ahu`, `?sign=directional`, `?sign=ranch`, `?sign=logo`, `?sign=private`, `?sign=no`, `?sign=kapu`, `?sign=address`, `?sign=utility&preset=parking` (preset aliases also work, e.g. `?sign=parking`).

- **Map sign** — JP East Dock concept above.
- **Ahupua‘a** — brown cairn panel + name plate.
- **Directional** — Secret Island hanging sign from Andy's photos: brown 4"×4" post + crossarm (≈3'-6"), chain-hung board(s) ≈32"×7½" with white distressed stencil lettering, arrow right/left or rectangular, 1–2 editable boards with presets (Showers, Changing Rooms, Restrooms, Beach, Dock, Secret Island), sway toggle. Overall ≈7'-6" (estimated from photos). PNG/SVG/GLB exports; GLB in feet.

- **Ranch** — KUALOA RANCH horse sign from Andy's photo: live-edge weathered wood slab ≈42"×48", longhorns mounted across the top (span ≈60"), white serif KUALOA / RANCH lettering (editable), painted white horse head with black mane (toggle), horns toggle, two short posts. Overall ≈5'-6" high (estimated from photo). PNG/SVG/GLB exports; GLB in feet.

`directional.html` redirects to `?sign=directional`.

- **Logo** — Kualoa Ranch logo sign using Andy's supplied artwork file exactly as uploaded (`assets/kualoa-ranch-logo.jpg`, 1206×727 JPEG), no redraw, on a panel ≈66"×40" (artwork aspect preserved) with two posts, overall ≈6'-0" high. PNG/SVG/GLB exports embed/use the exact image; GLB in feet.

- **Private** — Private Property sign ideas, panel ≈53"×59" on two posts, overall ≈6'-3" high, editable heading/body, green/white or brown/white, PNG/SVG/GLB exports. Variants: **A Classic** (PRIVATE PROPERTY / Private Nature Reserve / No Trespassing); **B Wordy/friendly** (beach open for public access from the sand; ranch equipment, facilities, and Mōliʻi Fishpond access private); **C Directional boards** (brown hanging-board style: PRIVATE / Fishpond Access Private / Beach Access →).

- **No** — prohibition sign from Andy's photo: rounded panel ≈36"×19", maroon border/lettering (green variant), pale blue-white face with faint pink tropical leaf pattern, giant editable big word (default NO) + up to 3 stacked lines, presets No Stopping/Standing/Parking, No Trespassing, No Swimming, No Fishing, No Drones, screws, weathered pointed-top post, overall ≈4'-6" high (estimated). PNG/SVG/GLB exports.
- **Kapu** — KAPU sign from Andy's photo: upper rounded panel ≈43"×26" thick red border, huge red italic serif KAPU / PRIVATE PROPERTY / No Trespassing (all editable), lower panel ≈32"×15" NO TRESPASSING / VIOLATORS WILL BE PROSECUTED / Hawaii Revised Statutes §708-813, 708-814, 708-815 (editable, toggle), white pointed-top post, overall ≈5'-9" high (estimated). PNG/SVG/GLB exports.

- **Address** — address number sign from Andy's photo: rectangular panel ≈31"×15", red with white border/frame (green/blue/black variants), bold white editable number/text (default 49-345), double-sided toggle, single white center post, overall ≈4'-0" high (estimated). PNG/SVG/GLB exports.

- **Utility** — ranch operations preset library, panel ≈35"×27" on a wood post, overall ≈4′-8" high, editable symbol/title/subtitle, arrow, six color styles, double-sided toggle, PNG/SVG/GLB exports. 19 presets: Restrooms, Parking, No Smoking, No Drones, Caution Horses (diamond), Slippery When Wet (diamond), Deep Water (diamond), No Swimming, Trail Marker, Mile Marker, Evacuation Route, First Aid, AED, Speed Limit, Yield (triangle), Stop (octagon), Tour Check-In, Wristband Required, Photo Point. Deep-link `?sign=utility&preset=<key>` or alias `?sign=<key>` where key is restroom, parking, nosmoking, nodrones, horses, slippery, deepwater, noswimming, trail, mile, evacuation, firstaid, aed, speed, yield, stop, checkin, wristband, photopoint.
