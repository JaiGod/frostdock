# FROSTDOCK fully 3D-printed prototype: print files

276 parts, 66 unique part files, 44 ready-to-slice build plates (220 x 220 mm). Units: mm. Every file is a closed, manifold solid lying flat on z = 0, already in its print orientation.

## Which file to use (important)

- **Printing:** use the files in `plates/` (or `parts/`). Each plate fits a 220 x 220 mm bed and is under 40,000 triangles.
- **Tinkercad / viewing the whole vehicle:** `FROSTDOCK_assembled_whole_tinkercad.stl` (about 250,000 triangles, under Tinkercad's 300,000 limit; slightly simplified, for looking at only, not for printing).
- **Full-detail assembled model in 3 pieces:** `FROSTDOCK_assembled_1_...`, `_2_...`, `_3_...` (each under 300,000 triangles). They share one origin, so they line up in Blender or a slicer; Tinkercad drops each import on the ground separately, so line them up by hand there.
- Do not try to print the old combined layout file: it was a 1.1 m sheet of all parts and is too big for any bed or for Tinkercad.

## How to use these files

1. Easiest: slice each file in `plates/`. Each plate is one filament colour and fits a 220 x 220 mm bed. Plate origin is the bed centre.
2. Or print single parts from `parts/`. Print each one as many times as its quantity.
3. Settings for everything: PETG, 0.2 mm layers, 3 walls, 15-20 % infill, no supports, brim on tall parts (hull quadrants, dewar tubes, core segments).
4. PCM core segments (P-files named 'PCM core segment'): 4 walls and 5 top/bottom layers so the cavity holds liquid.

## Build plates

| File | Filament | Parts | Height | Est. filament |
|---|---|---|---|---|
| plates/clear_plate_01.stl | Clear / translucent PETG | P12 x1, P34 x1 | 100.0 mm | ~118 g |
| plates/clear_plate_02.stl | Clear / translucent PETG | P03 x1 | 100.0 mm | ~104 g |
| plates/clear_plate_03.stl | Clear / translucent PETG | P07 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_04.stl | Clear / translucent PETG | P07 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_05.stl | Clear / translucent PETG | P07 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_06.stl | Clear / translucent PETG | P11 x1 | 100.0 mm | ~117 g |
| plates/clear_plate_07.stl | Clear / translucent PETG | P02 x1 | 100.0 mm | ~104 g |
| plates/clear_plate_08.stl | Clear / translucent PETG | P06 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_09.stl | Clear / translucent PETG | P06 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_10.stl | Clear / translucent PETG | P06 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_11.stl | Clear / translucent PETG | P10 x1 | 100.0 mm | ~117 g |
| plates/clear_plate_12.stl | Clear / translucent PETG | P01 x1 | 100.0 mm | ~104 g |
| plates/clear_plate_13.stl | Clear / translucent PETG | P05 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_14.stl | Clear / translucent PETG | P05 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_15.stl | Clear / translucent PETG | P05 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_16.stl | Clear / translucent PETG | P09 x1 | 100.0 mm | ~117 g |
| plates/clear_plate_17.stl | Clear / translucent PETG | P04 x1 | 100.0 mm | ~104 g |
| plates/clear_plate_18.stl | Clear / translucent PETG | P08 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_19.stl | Clear / translucent PETG | P08 x1 | 100.0 mm | ~105 g |
| plates/clear_plate_20.stl | Clear / translucent PETG | P08 x1 | 100.0 mm | ~105 g |
| plates/grey_plate_01.stl | Grey PETG | P14 x6, P54 x1, P31 x5, P39 x1, P36 x1, P37 x1, P38 x1, P65 x12, P66 x84 | 105.0 mm | ~107 g |
| plates/grey_plate_02.stl | Grey PETG | P15 x4, P23 x5 | 105.0 mm | ~151 g |
| plates/grey_plate_03.stl | Grey PETG | P23 x1, P13 x1, P16 x1, P17 x1, P18 x1, P19 x1, P20 x1, P21 x1, P24 x1 | 105.0 mm | ~177 g |
| plates/grey_plate_04.stl | Grey PETG | P25 x1, P26 x1, P27 x1, P28 x1, P44 x2, P22 x3 | 105.0 mm | ~260 g |
| plates/grey_plate_05.stl | Grey PETG | P22 x9 | 105.0 mm | ~160 g |
| plates/grey_plate_06.stl | Grey PETG | P22 x6, P14 x3 | 105.0 mm | ~153 g |
| plates/grey_plate_07.stl | Grey PETG | P14 x9 | 105.0 mm | ~139 g |
| plates/grey_plate_08.stl | Grey PETG | P64 x1, P42 x2, P43 x1, P40 x1, P15 x2 | 165.1 mm | ~224 g |
| plates/grey_plate_09.stl | Grey PETG | P55 x1, P32 x1 | 18.0 mm | ~33 g |
| plates/grey_plate_10.stl | Grey PETG | P30 x1, P64 x1 | 99.0 mm | ~203 g |
| plates/grey_plate_11.stl | Grey PETG | P30 x1 | 99.0 mm | ~105 g |
| plates/grey_plate_12.stl | Grey PETG | P30 x1 | 99.0 mm | ~105 g |
| plates/grey_plate_13.stl | Grey PETG | P30 x1 | 99.0 mm | ~105 g |
| plates/grey_plate_14.stl | Grey PETG | P30 x1 | 99.0 mm | ~105 g |
| plates/blue_plate_01.stl | Blue PETG | P41 x1, P29 x12 | 9.0 mm | ~4 g |
| plates/white_plate_01.stl | White PETG | P57 x1, P58 x1, P45 x16, P33 x4 | 47.0 mm | ~81 g |
| plates/gold_plate_01.stl | Gold / silk-gold PETG | P51 x1 | 19.6 mm | ~72 g |
| plates/gold_plate_02.stl | Gold / silk-gold PETG | P50 x1 | 19.6 mm | ~72 g |
| plates/gold_plate_03.stl | Gold / silk-gold PETG | P49 x1 | 19.6 mm | ~72 g |
| plates/gold_plate_04.stl | Gold / silk-gold PETG | P52 x1 | 19.6 mm | ~72 g |
| plates/gold_plate_05.stl | Gold / silk-gold PETG | P53 x1 | 22.0 mm | ~93 g |
| plates/yellow_plate_01.stl | Yellow PETG | P61 x1, P59 x1, P60 x1, P62 x1, P63 x8 | 12.0 mm | ~58 g |
| plates/metal_plate_01.stl | Silver PETG | P56 x2, P46 x6, P47 x6, P48 x6 | 5.5 mm | ~45 g |
| plates/black_plate_01.stl | Black PETG | P35 x2 | 4.4 mm | ~0 g |

## Unique part files

| ID | File | Part | Qty | Filament | Size (mm) | Used in step |
|---|---|---|---|---|---|---|
| P01 | parts/P01_Hull_section_1_quadrant_1.stl | Hull section 1 quadrant 1 | 1 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P02 | parts/P02_Hull_section_1_quadrant_2.stl | Hull section 1 quadrant 2 | 1 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P03 | parts/P03_Hull_section_1_quadrant_3.stl | Hull section 1 quadrant 3 | 1 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P04 | parts/P04_Hull_section_1_quadrant_4.stl | Hull section 1 quadrant 4 | 1 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P05 | parts/P05_Hull_sections_2_4_quadrant_1.stl | Hull sections 2-4 quadrant 1 | 3 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P06 | parts/P06_Hull_sections_2_4_quadrant_2.stl | Hull sections 2-4 quadrant 2 | 3 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P07 | parts/P07_Hull_sections_2_4_quadrant_3.stl | Hull sections 2-4 quadrant 3 | 3 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P08 | parts/P08_Hull_sections_2_4_quadrant_4.stl | Hull sections 2-4 quadrant 4 | 3 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P09 | parts/P09_Hull_section_5_quadrant_1.stl | Hull section 5 quadrant 1 | 1 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P10 | parts/P10_Hull_section_5_quadrant_2.stl | Hull section 5 quadrant 2 | 1 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P11 | parts/P11_Hull_section_5_quadrant_3.stl | Hull section 5 quadrant 3 | 1 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P12 | parts/P12_Hull_section_5_quadrant_4.stl | Hull section 5 quadrant 4 | 1 | Clear / translucent PETG | 127 x 127 x 100 | 2 |
| P13 | parts/P13_Drawer_F_01_tray_1_front.stl | Drawer F-01 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P14 | parts/P14_Drawer_tray_2_F_01_to_F_06_open_outward.stl | Drawer tray 2, F-01 to F-06 (open outward) | 18 | Grey PETG | 55.2 x 53 x 105 | 5 |
| P15 | parts/P15_Drawer_tray_5_F_01_to_F_06_open_outward.stl | Drawer tray 5, F-01 to F-06 (open outward) | 6 | Grey PETG | 55.2 x 55.4 x 105 | 5 |
| P16 | parts/P16_Drawer_F_02_tray_1_front.stl | Drawer F-02 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P17 | parts/P17_Drawer_F_03_tray_1_front.stl | Drawer F-03 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P18 | parts/P18_Drawer_F_04_tray_1_front.stl | Drawer F-04 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P19 | parts/P19_Drawer_F_05_tray_1_front.stl | Drawer F-05 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P20 | parts/P20_Drawer_F_06_tray_1_front.stl | Drawer F-06 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P21 | parts/P21_Drawer_F_07_tray_1_front.stl | Drawer F-07 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P22 | parts/P22_Drawer_tray_2_F_07_to_F_12_open_inward.stl | Drawer tray 2, F-07 to F-12 (open inward) | 18 | Grey PETG | 55.2 x 53 x 105 | 5 |
| P23 | parts/P23_Drawer_tray_5_F_07_to_F_12_open_inward.stl | Drawer tray 5, F-07 to F-12 (open inward) | 6 | Grey PETG | 55.2 x 55.4 x 105 | 5 |
| P24 | parts/P24_Drawer_F_08_tray_1_front.stl | Drawer F-08 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P25 | parts/P25_Drawer_F_09_tray_1_front.stl | Drawer F-09 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P26 | parts/P26_Drawer_F_10_tray_1_front.stl | Drawer F-10 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P27 | parts/P27_Drawer_F_11_tray_1_front.stl | Drawer F-11 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P28 | parts/P28_Drawer_F_12_tray_1_front.stl | Drawer F-12 tray 1 (front) | 1 | Grey PETG | 57.5 x 55.1 x 103.1 | 5 |
| P29 | parts/P29_Drawer_handle.stl | Drawer handle | 12 | Blue PETG | 30 x 4 x 9 | 5 |
| P30 | parts/P30_PCM_core_segment.stl | PCM core segment | 5 | Grey PETG | 114.8 x 114.8 x 99 | 3 |
| P31 | parts/P31_PCM_fill_plug.stl | PCM fill plug | 5 | Grey PETG | 10 x 10 x 5.5 | 3 |
| P32 | parts/P32_PCM_face_plate.stl | PCM face plate | 1 | Grey PETG | 115 x 115 x 4.4 | 4 |
| P33 | parts/P33_Sight_port_insert.stl | Sight-port insert | 4 | White PETG | 8.6 x 8.6 x 3 | 4 |
| P34 | parts/P34_Inner_glow_ring.stl | Inner glow ring | 1 | Clear / translucent PETG | 65.4 x 65.4 x 4.4 | 4 |
| P35 | parts/P35_Hinge_block.stl | Hinge block | 2 | Black PETG | 7.9 x 7.1 x 4.4 | 4 |
| P36 | parts/P36_Latch_dog.stl | Latch dog | 1 | Grey PETG | 7.8 x 7.8 x 3.4 | 4 |
| P37 | parts/P37_Latch_dog.stl | Latch dog | 1 | Grey PETG | 7.8 x 7.8 x 3.4 | 4 |
| P38 | parts/P38_Latch_dog.stl | Latch dog | 1 | Grey PETG | 7.8 x 7.8 x 3.4 | 4 |
| P39 | parts/P39_Latch_dog.stl | Latch dog | 1 | Grey PETG | 7.8 x 7.8 x 3.4 | 4 |
| P40 | parts/P40_Bio_hatch.stl | Bio hatch | 1 | Grey PETG | 58.8 x 58.8 x 21 | 4 |
| P41 | parts/P41_Handwheel.stl | Handwheel | 1 | Blue PETG | 40 x 40 x 6 | 4 |
| P42 | parts/P42_Bio_dewar_tube.stl | Bio dewar tube | 2 | Grey PETG | 59.2 x 59.2 x 165.1 | 4 |
| P43 | parts/P43_Bio_dewar_tube.stl | Bio dewar tube | 1 | Grey PETG | 59.2 x 59.2 x 165.1 | 4 |
| P44 | parts/P44_Cryovial_rack.stl | Cryovial rack | 2 | Grey PETG | 54.8 x 54.8 x 60 | 4 |
| P45 | parts/P45_Cryovial.stl | Cryovial | 16 | White PETG | 12.6 x 12.6 x 47 | 4 |
| P46 | parts/P46_Heat_pipe_rod_piece_1_of_3.stl | Heat-pipe rod, piece 1 of 3 | 6 | Silver PETG | 175.7 x 5.5 x 5.5 | 3 |
| P47 | parts/P47_Heat_pipe_rod_piece_2_of_3.stl | Heat-pipe rod, piece 2 of 3 | 6 | Silver PETG | 175.7 x 5.5 x 5.5 | 3 |
| P48 | parts/P48_Heat_pipe_rod_piece_3_of_3.stl | Heat-pipe rod, piece 3 of 3 | 6 | Silver PETG | 170.7 x 5.5 x 5.5 | 3 |
| P49 | parts/P49_End_cap_petal.stl | End-cap petal | 1 | Gold / silk-gold PETG | 127 x 127 x 19.6 | 6 |
| P50 | parts/P50_End_cap_petal.stl | End-cap petal | 1 | Gold / silk-gold PETG | 127 x 127 x 19.6 | 6 |
| P51 | parts/P51_End_cap_petal.stl | End-cap petal | 1 | Gold / silk-gold PETG | 127 x 127 x 19.6 | 6 |
| P52 | parts/P52_End_cap_petal.stl | End-cap petal | 1 | Gold / silk-gold PETG | 127 x 127 x 19.6 | 6 |
| P53 | parts/P53_Heat_pipe_manifold_hub.stl | Heat-pipe manifold hub | 1 | Gold / silk-gold PETG | 99.2 x 99.2 x 22 | 6 |
| P54 | parts/P54_Boom_mast.stl | Boom mast | 1 | Grey PETG | 20 x 20 x 56 | 6 |
| P55 | parts/P55_Boom_crossbar.stl | Boom crossbar | 1 | Grey PETG | 20 x 170 x 18 | 6 |
| P56 | parts/P56_Heliotrope_coil.stl | Heliotrope coil | 2 | Silver PETG | 18.7 x 16.4 x 4.6 | 6 |
| P57 | parts/P57_Radiator_A.stl | Radiator A | 1 | White PETG | 80 x 142 x 7.4 | 6 |
| P58 | parts/P58_Radiator_B.stl | Radiator B | 1 | White PETG | 80 x 142 x 7.4 | 6 |
| P59 | parts/P59_Docking_ring_segment.stl | Docking-ring segment | 1 | Yellow PETG | 47 x 193.7 x 12 | 7 |
| P60 | parts/P60_Docking_ring_segment.stl | Docking-ring segment | 1 | Yellow PETG | 47 x 193.7 x 12 | 7 |
| P61 | parts/P61_Docking_ring_segment.stl | Docking-ring segment | 1 | Yellow PETG | 47 x 193.7 x 12 | 7 |
| P62 | parts/P62_Docking_ring_segment.stl | Docking-ring segment | 1 | Yellow PETG | 47 x 193.7 x 12 | 7 |
| P63 | parts/P63_Docking_latch.stl | Docking latch | 8 | Yellow PETG | 18 x 10 x 9 | 7 |
| P64 | parts/P64_Base_saddle.stl | Base saddle | 2 | Grey PETG | 190 x 60.5 x 30 | 7 |
| P65 | parts/P65_Drawer_stop_pin.stl | Drawer stop pin | 12 | Grey PETG | 6 x 6 x 7.5 | 5 |
| P66 | parts/P66_Dowel_3_x_12.stl | Dowel 3 x 12 | 84 | Grey PETG | 3 x 3 x 12 | 2 |

## Assembly steps

1. Print every plate (or every part at its quantity).
2. Hull: join each section's 4 quadrants with dowels (2 per joint face), then stack sections S1 (front, has LED pockets and stop-pin holes) to S5 (rear, closed cells) with dowels through the ribs.
3. Core: fill each PCM core segment through its port with gel or saltwater (leave ~10 % room to freeze) and push in the fill plug. Stack the 5 segments in the hull hub with the 18 heat-pipe rods (3 per line, spigot into socket) running through the sleeves.
4. Bio core and vault door: drop the 3 dewar tubes into the core bore (closed tube last), then the 2 racks and 16 vials. Fit the PCM face plate, glow ring, 4 sight-port inserts, 4 latch dogs, 2 hinge blocks, the bio hatch and the blue handwheel.
5. Drawers: for each drawer, slide trays 2-5 onto the tray in front of them (the dovetail slides in from the open side). Snap the blue handle into tray 1. Load food packets, slide the drawer into its cell (F-01 to F-12 run clockwise from the left), then push its stop pin into the small hole on section S1 above it.
6. Rear: fit the 4 end-cap petals and the manifold hub over the rod ends (dowels into the S5 rib), then the boom mast, crossbar, the 2 heliotrope coils and radiators A and B.
7. Front and base: fit the 4 docking-ring segments around the S1 rib and the 8 latches (dowel pivots). Set the hull on the 2 base saddles under the S1/S2 and S4/S5 joints. Paint the recessed hazard stripes black.
8. Test (HUNCH): pre-cool, load frozen packets, set the radiators and boom in a ventilated dry-ice box, and log temperatures nearest and farthest from the vault door. Cooling power is 0 W.

Note: printed heat pipes match the design but carry very little heat. The rod holes are 6.6 mm, so 6 mm copper or aluminium rod drops in if you want a stronger cold test.
