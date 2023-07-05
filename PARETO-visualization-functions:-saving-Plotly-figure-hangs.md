PARETO's visualization utilities make use of the package Plotly to generate plots and figures. In particular, PARETO's results module includes the functions `plot_bars()`, `plot_scatter()`, and `plot_sankey()` which can be used to generate bar charts, scatter plots, and Sankey diagrams, respectively. These plotting functions make use of a Plotly function called `write_image()` to save a figure in `.jpg`, `.pdf`, `.png`, or `.svg` format. Unfortunately, the `write_image()` function has a well-known bug in which it sometimes hangs, never finishing execution and not successfully saving the figure to the desired format. See the following relevant GitHub issues and StackOverflow threads on this issue:

- https://github.com/plotly/Kaleido/issues/80
- https://github.com/plotly/Kaleido/issues/98
- https://github.com/plotly/Kaleido/issues/110
- https://github.com/plotly/Kaleido/issues/134
- https://stackoverflow.com/questions/69016568/unable-to-export-plotly-images-to-png-with-kaleido
- https://stackoverflow.com/questions/70997997/not-able-to-save-plotly-plots-using-to-image-or-write-image

You can find more threads like these with a web search like "plotly write_image hangs'.

This bug crops up for users seemingly at random. If you encounter this issue while trying to use one of PARETO's plotting functions, we recommend trying to save the figure in `.html` format instead, or avoid saving the figure altogether. If these options are unsatisfactory, then we direct you to the above links where you can find other suggested workarounds.