# Check a UI change

Use the project's existing screenshot or browser capture route. ABDiff compares files you supply. Match viewport, display scale, platform, fonts, appearance, locale, fixture data, focus and scroll position. Wait for fonts, images and layout to settle. Freeze time and animation where possible. If results vary, compare two captures of the same state first.

## Unintended movement

Run the [exact comparison](image-comparison.md). Inspect the highest-ranked relevant crop and compare element bounds against the layout source. Two parallel bands on a heatmap can indicate movement. Check direction and distance against the actual frames or CSS before asserting a cause.

Example report for the bundled fixture, after verifying the CSS and rerendering it:

> Save sat 6 px lower than Cancel. Removing the vertical transform reduced the difference from 1,538 pixels to 0 at 640 × 249. Other viewport sizes remain unchecked.

## Intentional redesign

1. Compare the full screen and account for every changed region. A failing exact match is expected.
2. Verify the changed component against the approved target or stated requirement. If there is a target capture, use `--compare-area` to check that component.
3. Check unaffected pixels separately against the old baseline. If the agreed change is confined to a rectangle, use `--ignore-area` for that rectangle and report its bounds. Inspect the edges for clipping and spillover.
4. Repeat for the relevant themes, sizes and states. Verify interaction and accessibility separately where in scope. Never refresh snapshots just to make the check pass.
