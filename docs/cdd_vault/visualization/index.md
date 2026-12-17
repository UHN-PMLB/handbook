# Visualize and export curves

To compare curves, tick the molecules in the readout report and select **Launch Visualization**. You can also click a single curve in the readout report to open it. The plot opens in **CDD Visualization**, with one curve per run. The legend lists each run by date.

!!! note "One graph or one run"
    Opening the visualization from **View all readouts** in the protocol puts every run on one graph. To see the graph for a single run, open that run first (see [Open the readout](../results/index.md#open-the-readout)), select **View readouts**, and launch the visualization from there.

## Curve details

The **Curve details** panel on the right shows one curve at a time. Use the arrows next to **Curve** to move between curves. For each curve it shows the molecule, batch, protocol, run, and the fitted values (IC50, IC99, EC50, Hill slope, R², minimum, maximum, curve class, and N).

Under **Settings** in the panel, you can change the curve's color, marker, and line style. Tick **Hide curve** to remove it from the plot.

## Fix outliers and overrides

Select **Edit Outliers & Override** at the bottom of the panel. For the selected curve, you can:

- **Override** the IC50, IC99, or EC50 instead of using the calculated value (**Do Not Override** keeps the calculated value).
- Fix the curve's **Min**, **Max**, or **Slope** instead of using the **best fit**.
- Add a **Comment** explaining the change.
- **Hide** the curve.

## Plot settings

Select the gear icon at the top left of the plot to:

- Switch to summary curves
- Hide the grid, intercepts, or outliers
- Show whiskers as standard deviation or SEM, or show individual replicates
- Add an arbitrary line
- Add a secondary axis from another protocol

## Change labels and download the plot

Select **PNG** or **PDF** at the top of the plot. In the **Download** window, you can:

- Add a **Plot title**.
- Rename the **X** and **Y** axis labels (for example, the concentration or % negative control labels).
- Change the plot size, font sizes, and line weight.
- Choose which **Legend labels** to show, and rename them by editing the text boxes.
- Choose whether to include the CDD logo.

Then select **Download**.
