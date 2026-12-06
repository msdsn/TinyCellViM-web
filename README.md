# TinyCellViM in the browser

TinyCellViM finds the nuclei of a histopathology image in the browser, on the GPU of the computer that shows the
image. There is no server and nothing to install: the page reads the image from the disk, runs the network and its
post-processing through WebGPU, and draws the result. The image never leaves the computer.

This is the browser application of the paper

> E. Bozdemir, M. S. San, D. Klimstra, S. Nadeem.
> *TinyCellViM: Compact Cell-Level Analysis of H&E and IHC Histopathology Images with Local GPU Inference.*
> Manuscript under review.

For research use only. Not for diagnostic use.

## Use

1. Download this repository (all of it: the page needs the files next to it).
2. Open `index.html` in Chrome with a double click.
3. Choose **H&E nuclei** or **IHC positive / negative**, then drop an image on the page or choose a file.

| | |
|---|---|
| H&E nuclei | every nucleus of the image, and their number |
| IHC positive / negative | nuclei with and without the brown stain of a nuclear marker such as Ki-67, and the share of positive nuclei |

An image is a PNG or JPEG of a slide region at 40x (a switch on the page takes 20x), or a whole slide: an Aperio SVS
or another TIFF whose tiles are JPEG. Slides stored as JPEG 2000 are not read. The first screen lists public slides
of the Genomic Data Commons to try, and a link opens an example region.

The result is shown as a point or as a mask on every nucleus, and the line under the image gives the number of
tiles, the time and the GPU.

## What it needs

A browser with WebGPU. The page was run in Chrome on macOS and, for the measurements below, on Linux, where Chrome
needs its WebGPU flags (`--enable-unsafe-webgpu --enable-features=Vulkan`). The first analysis after the browser
starts takes a few seconds longer, while the GPU prepares its programs.

## Speed

Whole slides at 40x in Chrome, from the tissue mask to the list of nuclei, and the time per 256 x 256 tile for the
network with its post-processing on the GPU:

| GPU | Per tile | Ki-67 slide, 23,528 tiles | H&E slide, 24,624 tiles |
|---|---|---|---|
| NVIDIA RTX 3090 | 5.7 ms | 3:01 min | 2:51 min |
| Apple M2 Ultra | 8.6 ms | 3:46 min | 3:44 min |
| AMD RX 9060 XT | 9.5 ms | 4:21 min | 4:13 min |
| Apple M1 (MacBook Air 2020) | 85.3 ms | 36:48 min | 36:22 min |

## Files

| | |
|---|---|
| `index.html` | the application, one page |
| `tcv_engine.global.min.js` | the WebGPU engine, compiled: the network and the post-processing, including the watershed, on the GPU |
| `models/he.js` | the weights: TinyCellViM with seg links, trained on all three folds of PanNuke |
| `examples/` | the example region and the pictures of the public slides on the first screen |

The source of the engine is not part of this repository. The code of the network, its training and its evaluation,
and the pages and scripts behind the timings above are released separately, in the **TinyCellViM** repository.

## Licence

The page and the compiled engine are released under the Apache License 2.0 with the Commons Clause (see `LICENSE`):
they are free to use and share, but not to sell. The weights (`models/he.js`) are under CC BY-NC-SA 4.0, the licence
of PanNuke.

## Acknowledgements

The weights are trained on PanNuke. The example region is from slide TCGA-GM-A2DO of The Cancer Genome Atlas, and the
slides listed on the first screen are open-access slides of the Genomic Data Commons.
