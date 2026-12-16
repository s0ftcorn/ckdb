---
publish: true
title: 3D Printer
created: 2026-12-15T16:27:59.804+01:00
modified: 2026-12-16T17:01:28.105+01:00
---

# WORK IN PROGRESS

Gathered knowledge about 3d printers with an extra portion of subjectiveness.

# My print looks like shit troubleshooting guide

Assuming:

- Every screw is gud'n'toight (\<s> Screw until it cracks, back off half a turn \</s>)
- Your frame is square (check diagonally under 1mm is usually fine) and your axis are as slop free as possible
- Your leadscrew stays straight the entire Z travel (sorry queer peeps) and your belts tight (some people use a frequency app, depends on setup)
- No skipped steps on your stepper motors. Nothing snagging onto something when moving
- Everything that needs lubrication is lubricated (Grease or oil for Linear Ball Bearings, _never_ for igus bushings. Oil for Leadscrew), usually a case of "bigger the glob, better the job"

Then:

0. Good filament. Recommendations: [das filament](https://dasfilament.de/), [prusament](https://www.prusa3d.com/de/kategorie/prusament/)
1. Dry filament. Or in the words of Bob Ross "\[...] needs to be firm and dry, otherwise you end up being a mud mixer and you gonna be upset with me"
2. (nearly) force free movement of filament. If your extruder needs to pull hard on the filament it might skew the axis it sits on.
3. Precisely leveled print bed mounted rigid. Screws loosen with vibration, and your bed might weeble wooble. With a Z Probe the nozzle should touch a sheet of printer paper just so you can feel it while dragging. Adjust Z-Offset until this is case at Z=0.2, print on layer high calibration pattern, doesnt matter which one. Depending on filament you dont want to see gaps between extruded lines and maybe a tiny amount of squish.
4. Calibration done in the correct order: https://www.orcaslicer.com/wiki/guides/calibration\_guide.html
5. Somethings f'ed up. Nozzle chooched her last? Belt loosey goosey? Escalate investigation and/or call 0800-CORN

# Ballscrew VS Leadscrew VS Belt

- Belt/Riemen: Fast & Cheap but elastic -> some slop (neglible for 3d printing, relevant for maintenance)
- Ballscrew/Kugelumlaufspindeln: Precision up to 0.001mm, who needs that for a layer height of 0.1 with XY motion faster than 50mm/s?
- Leadscrew/Gewindespindel: ACME-Threads (Trapez)! T8x4

## Nomenclature

- "T" and "TR" both stand for "Trapezoidal"
- Pitch: Distance between screw threads (can get confusing with double or four start screws)
- Lead: Linear travel the nut makes per one screw revolution (single start -> lead = pitch)
- T8x2 is a lead screw with a nominal diameter of 8mm and a pitch/lead of 2mm (single start)
- To make stuff more confusing a T8x4 lead screw is often a T8x4(P2) or T8x4x2 leadscrew. Just buy the fitting nut with the leadscrew to avoid headaches.

# Linear Rods vs Rails

- Both depend on manufacturing quality
- Both can achieve same level of accuracy
- Both are affected by gravity, heavy axis -> bendy linear motion (Automatic Z tramming can balance this to some degree)
- Linear rods forgive misalignment more
- Linear rails need to be mounted to something, e.g. aluminimum extrusion, unless the axis is very light (bowden setup)
- Gud linear rod cheaper
- At least two linear rods per axis, in theory only one linear rail per axis. (Since one linear rail constrains movement in two directions, where as a linear rod only in one)

# Maintenance

TODO: Öl, Fett, Riemen, Düse, Reinigung
