# Measure a pair of images

Use the approved image first. Keep strict dimensions for aligned captures. If sizes differ, check the capture settings before considering any resize.

For an exact check of decoded pixels, run this from a shell in the working directory. Substitute the input paths. Use the project's scratch directory if it has one.

```sh
run=$(mktemp -d) || exit 3
rc=0
abd image before.png after.png \
  --metric absolute --threshold 0 \
  --pixel-tolerance 0 --max-changed-percent 0 \
  --regions --crops 3 --artifact-dir "$run/images" \
  --format json > "$run/result.json" || rc=$?
printf 'abd exit %s, results in %s\n' "$rc" "$run"
```

Read `ok`, `pixelComparison.changedPixelCount`, `comparedPixelCount` and `changedPixelPercent`. Pixel deltas use 8-bit premultiplied sRGB and alpha. File metadata and encoding can differ even when the pixels match.

- For perceptual similarity, use `--metric ssim` with the project's minimum score. The default is 0.99. Replace the exact metric and remove both pixel limits. Add `--pixel-report` for counts without enforcing them.
- To allow noise, apply an agreed pixel budget alongside the chosen metric. For example, `--pixel-tolerance 2 --max-changed-percent 0.1` allows up to 0.1% of compared pixels to differ by more than 2 in any channel. Both checks must pass. An absolute error limit of zero would still reject the noise.
- For a scoped check, add either `--compare-area x,y,width,height` or `--ignore-area x,y,width,height`. Use integer pixels from the top left. The rectangle must fit and leave pixels to compare. Report the scope. A scoped pass covers only the measured area.

Read `regions` for boxes in full-canvas coordinates. Follow a returned `crop` filename inside the artifact directory. Crops show the reference on the left. Boxes can include padding and multiple changes. A box's size does not measure displacement. If there are no useful crops, inspect `heatmap.png`. Region sensitivity affects grouping and detection, leaving the score unchanged.
