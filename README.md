# Plotframe Studio

Small, offline tools for turning numbers into presentation graphics. Each tool is one self-contained HTML file with editable data, three themes, animated playback and SVG export.

## Try it

Download the repository and open any tool's `index.html` in a modern browser. No build step, server, API keys or network access required. Paste up to six rows without a header. Use a decimal point and commas between fields. Labels can contain up to 17 characters without commas.

## Runlines

Plot overlapping jobs, see when each finishes and share the timeline as an SVG.

[Open source](runlines/index.html) · [12-second screen recording](runlines/demo.mp4) · [Download MP4](https://raw.githubusercontent.com/eraydikyologlu/plotframe-studio/main/runlines/demo.mp4)

[![Runlines example](runlines/preview.png)](runlines/demo.mp4)

Input order — Task, start, end (seconds)

```csv
Research,0,26
Plan,12,34
Write,34,67
Verify,39,74
Deliver,74,80
```

## Pairwise

Compare two measurements on the same scale. A hollow dot marks the starting value.

[Open source](pairwise/index.html) · [12-second screen recording](pairwise/demo.mp4) · [Download MP4](https://raw.githubusercontent.com/eraydikyologlu/plotframe-studio/main/pairwise/demo.mp4)

[![Pairwise example](pairwise/preview.png)](pairwise/demo.mp4)

Input order — Label, before, after

```csv
Paris,220,95
London,174,88
Tokyo,128,157
Seattle,248,116
Dublin,165,101
```

## Inference speed check

Measure which steps got faster and which regressed. Replace the sample with your own numbers.

[Open source](models-change/index.html) · [12-second screen recording](models-change/demo.mp4) · [Download MP4](https://raw.githubusercontent.com/eraydikyologlu/plotframe-studio/main/models-change/demo.mp4)

[![Inference speed check example](models-change/preview.png)](models-change/demo.mp4)

Input order — Label, before, after

```csv
Load,330,170
Tokenize,12,10
Prefill,160,187
Decode,381,240
Stream,45,39
```

## Local checks

Change the last value, switch the theme and export. Open the SVG separately to check that the title and values match. Enter a malformed row to check that export is disabled. Restore the sample with Reset.

All sample data is fictional. Each recording uses the actual interface and a synthesized soundtrack. Code and examples are available under the [MIT license](LICENSE).
