# Slanted-edge sharpness tester (MTF) for a phone camera

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yendetig-max/slanted-edge-mtf/blob/main/slanted_edge_mtf.ipynb)

I measure how sharp my phone camera is using a homemade target and Python. The method is the slanted-edge approach behind the ISO 12233 test standard. I also show how focus and zoom change the result.

## Goal

Take photos of a tilted black-and-white edge, turn them into an MTF curve, and compare in-focus, 2x zoom and defocused shots with one sharpness number each.

## Background: what is MTF?

MTF (modulation transfer function) shows how much contrast a camera keeps as details get finer. A sharp camera keeps high contrast, so its curve stays high. A blurry camera loses contrast quickly, so its curve drops.

**MTF50** is the detail level, in cycles per pixel, where contrast falls to 50%. It is a common one-number sharpness score: higher means sharper.

## How I took the photos

- **Target:** a strip of black paper on white paper. Its long edges lean slightly from vertical. A small tilt lets the method measure detail finer than one pixel.
- **Phone:** OPPO K13x 5G (rear camera), JPEG photos, daylight.
- **Shots:** 3 in focus at 1x, 1 at 2x zoom, 1 deliberately defocused.

## Method

1. Convert each photo to grayscale and roughly undo the phone's gamma (gamma 2.2).
2. Find the black strip and crop a small window (110 x 250 pixels) around its left edge.
3. Find the edge position in every row and fit a straight line through them.
4. Measure each pixel's distance from that line, then average the brightness in quarter-pixel steps. This gives the edge spread function (ESF).
5. Take the slope of the ESF to get the line spread function (LSF), and apply a Hamming window.
6. Run an FFT. The result is the MTF curve, and MTF50 is where it falls to 0.5.
7. Also measure the edge width: how many pixels the edge takes to go from 10% to 90% brightness.

The code was checked on simulated blurred edges with known answers, and it matched the theory within about 1-2%.

## Results

| Shot | MTF50 (cycles/pixel) | Edge width 10-90% (pixels) |
| --- | --- | --- |
| in focus 1 | 0.47 | 1.0 |
| in focus 2 | 0.44 | 1.0 |
| in focus 3 | 0.51 | 0.8 |
| defocused | 0.06 | 8.2 |
| 2x zoom | 0.41 | 1.2 |

![MTF curves](mtf_curves.png)

![Where I measured](measured_regions.png)

What the results show:

- **Defocus:** MTF50 dropped from 0.44-0.51 (in focus) to 0.06, about 8 times lower. The edge grew from about 1 pixel wide to about 8 pixels wide.
- **2x zoom:** MTF50 was 0.41, slightly below the in-focus shots (0.44-0.51). With only one 2x shot, I cannot say whether this small drop is real or just shot-to-shot variation.
- **Repeatability:** my three in-focus shots ranged from 0.44 to 0.51, so differences smaller than that are not meaningful.
- **Curves above 1:** this is the phone's own sharpening, not an error.

## Limitations

- Phone JPEGs are already processed (sharpening, noise reduction, gamma). The numbers compare my own shots and are not lab-grade measurements.
- I measured only the left edge of the strip. The right edge had a pale fringe that made its curve wobbly, so I did not use it.
- The strip is hand cut and slightly uneven, so I use a short crop in the middle of the strip.
- The photos were handheld, and the amount of defocus was not controlled.
- Values in cycles per pixel depend on the image size, so I only compare photos taken at the same resolution. A different image size gives different numbers for the same camera.

## Run it yourself

1. Click the "Open in Colab" button above.
2. Run the cells from top to bottom.
3. When asked, upload your own photos of a black strip on white paper.
4. The notebook shows the measured regions, the MTF curves and a results table.

## What I learned

- This was my first project in Python, and I did it in my first semester using only my phone and Google Colab. I took the photos, ran the notebook and read the results myself.
- I learned that "sharpness" can be turned into a number. My in-focus photos scored about 0.44-0.51 and the defocused one scored 0.06. The edge width told the same story: about 1 pixel in focus and about 8 pixels defocused.
- I was surprised that my curves went above 1. I learned this is because the phone sharpens its photos, so my numbers describe the phone's whole image processing and not just the lens.
- I also learned why the edge is tilted. Each row of pixels crosses the edge at a slightly different spot, so combining all the rows lets me measure detail smaller than one pixel.
- My three in-focus photos gave slightly different numbers even though I took them the same way. So I now know small differences between shots are not meaningful, and I should take several photos before comparing anything.
- The numbers depend on the image size. When I tested a smaller copy of the same photos, I got different values, so I only compare photos of the same size.

## Next steps

- Repeat with the phone propped on books and a printed edge.
- Try the front camera and compare it with the rear camera.
- Build a mini ISP pipeline from a raw .dng photo (my next project).

## Acknowledgements

The method follows the slanted-edge approach used in the ISO 12233 test standard.
