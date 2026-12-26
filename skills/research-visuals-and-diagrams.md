---
name: research-visuals-and-diagrams
description: "Translate verified research evidence into legible diagrams and charts with traceable numbers, honest scales, and accessible color palettes."
---

# Research Visuals and Diagrams

## Start with evidence and a visual question

Use this procedure when a diagram or chart will make a verified research finding easier to inspect. Write the intended takeaway as a single claim, then build an evidence table before choosing colors or layout. Each row needs source ID, source locator, date, population, unit, denominator, value, uncertainty, and transformation history. Mark missing values as missing, not zero. Keep measured, estimated, and illustrative values distinct throughout the pipeline.

Choose the representation from the task. Use a dot plot for comparisons, a line for ordered time, bars for magnitude, and a diagram for relationships or process. A flowchart does not establish causality, and a smooth curve can imply intermediate observations that were never measured. When there are only two small numbers, a sentence or compact table may communicate the result more accurately than a decorated chart.

## Normalize without erasing meaning

Check units, time zones, population definitions, and denominators before combining series. A change from 40 to 50 percent is 10 percentage points and a 25 percent relative increase. Label which one is plotted. For rates, retain both numerator and denominator so weighting remains reproducible. Do not average subgroup percentages when group sizes differ unless equal weighting is the intended statistic. Preserve unrounded values for calculations and round only at display time.

Retain a transformation log containing input IDs, filters, grouping keys, formulas, excluded rows, and output row count. If code computes a figure, keep the code and execution receipt with the data artifact. Independently check at least one computed value by a simple calculation and test row totals or conservation rules where applicable. A chart rendered without errors can still plot a wrong join or an incorrectly sorted time axis.

## Use honest scales and uncertainty

Start bar lengths at zero because viewers interpret length as magnitude. A line or dot plot may use a restricted range when it helps show variation, but label the bounds clearly and explain consequential truncation. Use logarithmic axes only for positive values and show the scale explicitly; equal visual intervals then represent ratios, not equal differences. Avoid dual axes that make unrelated trends appear aligned. Prefer separate panels with labeled units.

Show uncertainty using an encoding matched to the statistic: confidence interval, credible interval, observed range, or standard deviation. Name the interval and coverage rather than calling every band an error range. Do not turn missing measurements into a continuous line without marking the interpolation. Include sample sizes when they affect interpretation. Compare series over matching intervals and flag revisions or changes in measurement method that break comparability.

## Make diagrams auditable

Give each node a stable evidence ID and a short label. Pick one reading direction and keep edge meanings consistent. Solid arrows might mean observed transfer; dashed arrows might mean a proposed relationship, but include a legend and explicit labels so line style is not the only cue. Put assumptions beside the relevant edge rather than hiding them in a distant note. Avoid drawing an arrow when the evidence supports only coexistence or correlation.

Keep a single view to a manageable number of concepts, such as 6 to 10 main nodes, and split dense detail into a second view. For sequence diagrams, preserve ordering and distinguish request acceptance from completed effect. For architecture views, show boundaries that matter to the question, such as application validation versus provider response. Do not invent internal components simply to make the diagram look complete.

## Design for the delivery size

Test the actual target width, for example 720 pixels in a report column. Aim for labels that remain at least 12 to 14 pixels at that size and adjust for the destination. Use direct labels where possible and avoid a legend that requires constant cross-reference. Provide sufficient text contrast, with 4.5 to 1 as a baseline for ordinary text, and redundant symbols or patterns for categories. Inspect grayscale and common color-vision simulations; distinguishability is not guaranteed by palette names.

Provide an accessible text explanation and the underlying data table. Interactive values must be available through keyboard navigation as well as hover. For export, use a vector format when supported for crisp labels and a sufficiently sized raster fallback when necessary. Preserve font choices or embed fonts where licensing permits. Record dimensions and export settings with the artifact.

## Release checks

Inspect the exported file itself at intended size. Check clipped labels, legend order, axis units, decimal precision, missing glyphs, source notes, and the correspondence between table and plotted values. Spot-check the largest, smallest, and one middle value against the evidence ledger. Verify that the caption states the actual supported claim and its limitations. Deliver the figure, accessible explanation, data table, and reproducible transformation record; aesthetic polish cannot substitute for traceable numbers.
