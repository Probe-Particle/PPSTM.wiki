# General
Tested on Linux local machines and computational clusters and MAC.
Ensure you have [Conda](https://conda.io) installed.

# Linux

Choose the environment that best fits your needs:
- **Full Environment (ppstm):**
   ```bash
   conda env create -f environment.yml
   conda activate ppstm
   python -m ipykernel install --user --name=ppstm
   ```

- **Dev Environment with Intel GPU (ppstm-dev):**
   ```bash
   conda env create -f environment_dev_gpu_intel.yml
   conda activate ppstm-dev
   python -m ipykernel install --user --name=ppstm-dev
   ```

- **Dev Environment with system-wide ICDs (ppstm-dev):**
   ```bash
   conda env create -f environment_dev_icd_system.yml
   conda activate ppstm-dev
   python -m ipykernel install --user --name=ppstm-dev
   ```

- **Minimal Environment (ppstm-min):**
   ```bash
   conda env create -f environment_min.yml
   conda activate ppstm-min
   ```
# MAC:

- **Full Environment (ppstm):**
   ```bash
   conda env create -f environment_mac.yml
   conda activate ppstm-mac
   python -m ipykernel install --user --name=ppstm-mac
   ```

*Note: macOS support has not working OCL at this very moment.*