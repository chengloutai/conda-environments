# Conda Environment Setup Guide

## Environment Overview

| Name | Path | Purpose |
|------|------|---------|
| `Work_Space_ML` | `/Users/zhengloutai/environment/Work_Space_ML` | Machine Learning & Data Science |
| `Work_Space_Nordic` | `/Users/zhengloutai/environment/Work_Space_Nordic` | Nordic BLE & Embedded Development |

---

## Quick Start

```bash
# Activate ML environment
conda activate Work_Space_ML

# Activate Nordic environment
conda activate Work_Space_Nordic

# Deactivate
conda deactivate

# List all environments
conda env list
```

---

## Work_Space_ML Packages

**Conda packages:**
- numpy, pandas, scipy, scikit-learn, matplotlib
- jupyter, jupyterlab, spyder, ipython, pyqt

**Pip packages:**
- wandb, gymnasium, mujoco, gym
- pydantic, tqdm, gitpython, trimesh
- sentry-sdk, absl-py, etils, fsspec

---

## Work_Space_Nordic Packages

**Conda packages:**
- numpy, pyserial, pyyaml, click=7
- pyobjc-core, pyobjc-framework-cocoa

**Pip packages:**
- nrfutil, bleak, pc-ble-driver-py, pyspinel
- intelhex, protobuf==3.20.3, behave
- crcmod, ecdsa, libusb1, piccata

---

## How to Create New Environment

### Method 1: Named environment (recommended)
```bash
# Create with name (stored in ~/.conda/envs/)
conda create -n my_env python=3.10

# Activate by name
conda activate my_env
```

### Method 2: Prefix path environment
```bash
# Create at specific path
conda create --prefix /path/to/my_env python=3.10

# To enable name activation, create symlink:
ln -s /path/to/my_env ~/.conda/envs/my_env

# Then activate by name
conda activate my_env
```

---

## Install Packages

```bash
# Conda packages
conda install -n my_env numpy pandas matplotlib

# With conda-forge channel
conda install -n my_env -c conda-forge package_name

# Pip packages (activate first)
conda activate my_env
pip install package_name
```

---

## Export & Recreate Environment

```bash
# Export to YAML
conda env export -n my_env > environment.yml

# Export simple list (cross-platform)
conda list -n my_env --export > requirements.txt

# Recreate from YAML
conda env create -f environment.yml

# Recreate from simple list
conda create -n my_env --file requirements.txt -c conda-forge
```

---

## Delete Environment

```bash
# Remove by name
conda env remove -n my_env

# Remove by path
rm -rf /path/to/my_env

# Also remove symlink if exists
rm ~/.conda/envs/my_env
```

---

## Conda Configuration

環境存放在 `/Users/zhengloutai/environment/`，透過 `.condarc` 設定讓 conda 識別：

**~/.condarc 內容：**
```yaml
channels:
  - defaults

envs_dirs:
  - /Users/zhengloutai/environment

env_prompt: ({name})
```

---

## Troubleshooting

### 問題：環境顯示沒有名稱
**症狀：** `conda env list` 顯示環境路徑但沒有名稱

**原因：** 環境路徑不在 `envs_dirs` 設定中

**解決方法：**
```bash
# 將環境路徑加入 envs_dirs
conda config --append envs_dirs /Users/zhengloutai/environment
```

### 問題：環境重複顯示
**症狀：** 同一個環境出現兩次（一次有名稱，一次沒有）

**原因：**
1. `~/.conda/envs/` 裡有 symlink 指向實際環境
2. 實際環境路徑也在 `envs_dirs` 中

**解決方法：**
```bash
# 刪除重複的 symlink
rm ~/.conda/envs/Work_Space_ML
rm ~/.conda/envs/Work_Space_Nordic

# 確保 .condarc 只設定實際環境路徑
conda config --show envs_dirs
```

### 問題：aau_token_host 錯誤警告
**症狀：** `Unexpected error writing token file: ~/.conda/aau_token_host`

**解決方法：**
```bash
rm ~/.conda/aau_token_host
```

---

## Notes

1. **Package conflicts:**
   - `nrfutil` requires `click~=7.0`
   - `wandb` requires `click>=8.0`
   - Solution: separate environments

2. **Clean conda cache:**
   ```bash
   conda clean --all
   ```
