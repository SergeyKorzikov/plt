# PLT

A visualization trainer based on image-to-sound sensory substitution (the principle behind The vOICe by P. B. L. Meijer; an independent Web Audio implementation).

## Training loop
Difficulty level → "Start" → countdown (close your eyes) → N sound scans of the shape → double beep "open your eyes" → compare and rate (match / partial / no match) → "Next".

## Encoding
- Horizontal = time, scanned left to right (1 s by default).
- Vertical = pitch, exponential 500–5000 Hz (top is high).
- Brightness = loudness. Stereo: the sound pans from the left ear to the right.
- 64×64 raster.

## Levels
1 Lines · 2 Lines & angles · 3 Simple shapes · 4 Simple shapes+ (rotations, fill) · 5 Polygons · 6 Distorted shapes · 7 Curves · 8 Mixed outlines · 9 Two shapes · 10 Scenes (2–3 shapes)

## "Letters & words" mode
1 Simple letters (E, F, H, I, L, T) · 2 Diagonal letters · 3 Round letters · 4 Any letter · 5 Two letters · 6 3-letter words · 7 4-letter words · 8 5-letter words · 9 6–7-letter words · 10 Long words (8–10 letters)

The window stretches to fit the word; by default the scan gets proportionally longer so the time per letter stays constant. A lowercase option is available.

Statistics are stored in the browser's localStorage and can be exported to CSV (time, level, shape, rating, scan duration, number of repeats).
