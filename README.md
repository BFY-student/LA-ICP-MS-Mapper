# LA-ICP-MS Mapper

Turn LA-ICP-MS signal matrices into single-element maps or RGB overlays of two or three elements. The tool runs offline in your browser. Your files stay on your computer.

## Quick start

1. Open [LAICPMS_mapper.html](./LAICPMS_mapper.html) on GitHub, click **Download raw file**, then open the saved file in a modern browser.
2. Select **English** or **中文** in the header. Try the simulated data. Move the **asinh** slider to see how it changes the contrast of weak signals.
3. Drag one to three `.xlsx` files onto the page. For an overlay, choose a different RGB color for each channel. Click a channel name to adjust its contrast and percentile limits.
4. Hover over a pixel to read the original values. Click **Export PNG** to save the full map at 600 dpi.

## Prepare your XLSX files

Use **one unencrypted `.xlsx` workbook per channel**. The mapper opens the `Data` worksheet if present. Otherwise, it opens the first worksheet. You can switch sheets after import.

- Start the signal matrix at **A1**, the top-left pixel. Columns run to the right and rows run down. Each cell represents one measurement.
- Include only numeric signal values and blanks. Remove headers, row numbers, coordinate columns, units and error values such as `#N/A`. If you use formulas, recalculate and save the workbook in Excel first.
- Keep zeros and negative readings. Leave missing measurements blank. The mapper shows them in gray and trims empty rows and columns at the bottom and right edges.
- The matrix can contain up to 4 million cells, with at most 8,192 rows and 8,192 columns. The uncompressed worksheet XML must fit within 128 MiB.

To try the example below, paste the tab-separated values into cell **A1** of a blank worksheet. The empty cell at **B2** represents a missing measurement.

```text
12	18	25	30
-2		40	55
0	65	80	10000
```

For an **RGB overlay**, use two or three matrices with the same dimensions, orientation and spatial alignment. The mapper checks dimensions only. Align the scans before importing them. A blank in any channel makes the corresponding overlay pixel gray.

## Choose a color range

**Color range** sets the signal values at the two ends of the color scale. Values outside the range share the nearest endpoint color. Hover over a pixel to see its original value, even when its color is clipped.

| Setting | Display limits | When to use it |
| --- | --- | --- |
| Full range (min to max) | Minimum to maximum | Inspect peaks. Default for single-element maps. |
| Upper limit P99.9 | Minimum to the 99.9th percentile | Try this first if a few high readings hide detail. |
| Upper limit P99.5 | Minimum to the 99.5th percentile | Reduce the influence of bright spots. Default for each overlay channel. |
| Upper limit P99 | Minimum to the 99th percentile | Reveal more detail in weaker signals when brighter areas can share one color. |
| Custom percentiles | 0 ≤ lower < upper ≤ 100 | Limit both low and high extremes, for example P1 to P99. |

Percentiles use all numeric cells in the selected sheet, including zeros and negatives. Blanks are excluded. The mapper interpolates linearly between sorted readings.

In the example above, **Full range** spans −2 to 10,000. Set **Custom percentiles** to 0 and 90 to move the upper limit to 80. The values 80 and 10,000 now share the top color, leaving more colors for the other readings.

The **asinh scale** controls contrast within the range using `asinh(signal / scale)`. A smaller scale generally makes weak signals easier to see. Neither control changes the source data.

Each overlay channel has its own display scale. Mixed colors show relative signal patterns and cannot be interpreted as concentration ratios.
