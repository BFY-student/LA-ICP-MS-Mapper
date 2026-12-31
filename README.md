# LA-ICP-MS Mapper

Turn LA-ICP-MS signal matrices into single-element maps or RGB overlays of two or three elements. The tool runs offline in your browser. Your files stay on your computer.

## Quick start

1. Open [LAICPMS_mapper.html](./LAICPMS_mapper.html) on GitHub, click **Download raw file**, then open the saved file in a modern browser.
2. Select **English** or **中文** in the header. Try the simulated data. Move the **asinh** slider to see how it changes the contrast of weak signals.
3. Drag one to three `.xlsx` files onto the page. For an overlay, choose a different RGB color for each channel. Click a channel name to adjust its contrast and percentile limits.
4. Hover over a pixel to read the original values. Click **Export PNG** to save the full map at 600 dpi.

## Input format

Use one workbook per channel. Place the numeric matrix in the `Data` sheet starting at **A1**, with no headers or coordinate labels. Leave missing values blank. For overlays, use matrices with identical dimensions and matching spatial coordinates. The mapper checks dimensions but does not align scans.

Each channel has its own display scale. Mixed colors show relative signal patterns and cannot be interpreted as concentration ratios.
