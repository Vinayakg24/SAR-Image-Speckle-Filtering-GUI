# SAR Image Speckle Filtering GUI
## Project Overview
This repository contains a Python-based desktop application for applying various speckle reduction filters to Synthetic Aperture Radar (SAR) images. Speckle noise is a granular pattern that inherently degrades SAR image quality, and filtering is a crucial preprocessing step for accurate analysis.

This tool provides an intuitive Graphical User Interface (GUI) built with Tkinter to load a SAR image, select and apply a filter, visually compare the original and denoised results, and save the output.

## SAR Image Data
This tool is designed to work with single-band SAR images in GeoTIFF (.tif) format.

The specific image used for testing and shown in the screenshot is a Sentinel-1 GRDH (Ground Range Detected High Resolution) product with the filename:
"S1A_IW_GRDH_1SDV_20220917T004941_20220917T005006_045041_056241_252A.tif"

## Implemented Filters
1. Mean & Median
2. Lee
3. Kuan
4. Frost
5. Kuwahara
6. Wavelet Denoising
7. Guided Filter
8. Extended Adaptive Wiener Filter (EAWF)
9. Extended Guided Filter (EGF)

## Technologies Used
- Python
- Tkinter for the GUI
- scikit-image & SciPy for filtering algorithms
- NumPy for numerical operations
- Matplotlib for image display
- tifffile for reading and writing GeoTIFF files
