# Validate a model from several angles

Pair 1–32 renders by identical filenames directly inside `reference/` and `candidate/`. Match camera pose, focal length, framing, resolution, lighting and render settings per view. Reserve additional views for the final check when available.

For transparent PNGs use alpha masks. This example uses the teapot fixture's 87% minimum. Choose the real project's agreed minimum before iterating.

```sh
run=$(mktemp -d) || exit 3
rc=0
abd image --batch reference/ candidate/ \
  --metric silhouette --mask-source alpha --threshold 0.87 \
  --crops 3 --artifact-dir "$run/images" --format json \
  > "$run/result.json" || rc=$?
printf 'abd exit %s, results in %s\n' "$rc" "$run"
```

Read `report.json` and `sheet.png` in `$run/images/`. Inspect `worstView` and each `views[].comparison`. In the sheet, orange belongs to the reference, cyan to the candidate and gray to both.

- `silhouette.iou` is the foreground area shared by the shapes divided by the area covered by either. Multiply by 100 for percentage overlap. Every pair must meet the minimum.
- `meanContourDistance` and `maxContourDistance` measure distances to the nearest opposite outline in both directions, in pixels. Add `--max-contour-distance` with an agreed pixel limit to catch local shifts even when overlap passes.
- Check `silhouette.status` and the view's `left-mask.png` and `right-mask.png` if a score looks wrong. An empty mask or two full alpha masks fail. For opaque silhouettes on a plain background, use luminance with a fixed mask threshold and invert for a dark subject.

Inspect a paired crop under the view's `directory` to identify a specific change. Track all views after each model edit. Keep camera settings fixed. A silhouette cannot reveal an interior dent or prove a mesh intersection. Compare shaded renders separately and check the reserved angles before reporting success.
