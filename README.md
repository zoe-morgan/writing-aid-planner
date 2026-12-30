# Writing aid weight planner

A small web tool for choosing the next weight to test in a 3D-printed writing aid.

My team designed a weighted grip for someone whose hand tremor makes writing hard. After testing, she asked for more weight. The grip's cartridge has eight pockets for M4 nuts, so I needed a way to plan each filling and compare the results.

## What it does

- Shows the weight added by any mix of nuts in the eight pockets
- Tells you whether the weight is even around the pen
- Records each trial: weight, control, comfort and a comment
- Shows which weight has the best control rating so far

## Run it

Open `index.html` in a browser. Keep `aid.mp4`, `aid-poster.jpg`, `first-version.mp4`, `first-version-poster.jpg`, `section.png` and `components.png` in the same folder. Trials are saved only in your own browser.

## Limits

- The nut weight (0.8 g) is approximate. Weigh your own nuts and change it.
- The limit of 17 nuts per pocket is estimated from our drawing.
- The trials shown at first are samples, not real test results.
- This is a design aid, not medical advice.

## Credits

The writing aid was designed by a three-person team in the First-Year Design Cornerstone at Johns Hopkins University. I built the planner with Claude, which wrote the first version of the code.
