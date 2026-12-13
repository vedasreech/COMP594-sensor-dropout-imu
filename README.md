# Sensor-Dropout Training for Robust Joint-Angle Prediction in Transtibial Prosthesis Users with Missing IMUs

Code for the COMP 594 (Penn State Harrisburg, Fall 2026) paper by Veda Sree Chalasani and Sayed Mohsin Reza.

The notebook `COMP 594 veda code final RUN_OUTPUT.ipynb` reproduces every step and every reported value of the paper, from the raw dataset files to the tables and figures. It is saved with its outputs.

## Data

The notebook uses the public dataset of 30 transtibial prosthesis users by Samala et al. (2024):

- Paper: https://doi.org/10.1038/s41597-024-03677-3
- Data (figshare): https://doi.org/10.6084/m9.figshare.25698006.v1

The data are not included in this repository. Download them from figshare and set the data folder path at the top of the notebook (it was run from Google Drive at `/content/drive/MyDrive/Gait_analysis`).

## Requirements

Python 3 with PyTorch, NumPy, SciPy, pandas, matplotlib, and ezc3d. The notebook was run on Google Colab with a Tesla T4 GPU.
