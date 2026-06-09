# Photoacoustic Fingerprinting - Recurrent Neural Network (PAF-RNN)
## Author: Colton McGarraugh, Yao Lab @ Duke University
- This code walks through the generation of synthetic photoacoustic fingerprints based on selected wavelengths, molecules, and fluence variables.
- The fingerprints can then be used to train a recurrent neural network
- The network's output can be compared to non-negative least squares (NNLS) 
- Parity plots, linear discriminant anaylsis (LDA), and spectral overlap piecharts are the primary comparisons
- Histograms of molecular fractions, SNR distribution, and fluence parameters are displayed to show even and fair trainig samples
- Training and test samples are split to ensure unique fingerprints between sets

## Downloads 
- The Jupyter Notebook "PAF_RNN_McGarraugh.ipnyb"
- The CSV/XLSX files for the molecules' absoprtion coefficient spectra

## Environment
- The python environment "my_venv_3" has all necessary downloads.

## Usage
- The user can load the libraries and select the wavelengths to be used for training
- For synthetic data generation, there are multiple options for concentrations to be generated in specific pairs or biological contexts
- Plots for synthetic data generation include histogram analysis (SNR, depth, concentrations), ternary plot, and fingerprint samples
- The user can select the range of SNR values for fingerprint generation and maximum depth for fluence driven distortion
- The user can select the Train/Val/Test split sizes, RNN hidden layer number and size, learning rate, patience, etc.
- Once the model is trained, the Train/Val Loss curves will appear
- The model's results can be compared to NNLS via Linear Discriminent Analysis, spectral overlap pie charts, R2, RMSE and Slope calculated from Parity Plots
