# MATH310 — Solar Panel Performance

The notebook follows the supplied 50-cell outline and retains all Markdown and Python source cells from the uploaded notebook. Added cells provide numerical results, plots, and verification. The CSV reproduces the 22 rows supplied with the project; no missing irradiance–temperature combinations were filled in. See the notebook for the original attribution and references. The four JPEGs are project-created schematics, not photographs or measurement records.

## Run the project

1. Extract the entire ZIP, keeping the folders together.
2. In a terminal, change into the extracted project directory and install dependencies: `python -m pip install 'pandas>=2.1' numpy matplotlib pillow jupyterlab`.
3. Run `cd notebooks` and then `jupyter lab`. Open `Solar_Panel_Performance.ipynb` and select **Restart Kernel and Run All Cells**.

The working directory must be `notebooks/` so the unchanged CSV path and the relative image paths resolve. The bundled notebook already contains outputs from a clean execution. Its final cell independently checks interpolation, derivatives, roots, and image decoding.

## Reading the results

The held-out 15 °C test is extrapolation, not interpolation. The derivative calculations retain the original scaled steps and convert them back to physical units. Bisection residuals are measured in watts against the interpolated curves, not against an independent observation.
