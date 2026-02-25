# Image Batch Resizer

The Batch Resizer is a robust, headless utility designed for high-quality image preprocessing. It is specifically optimized for VLM (Vision Language Model) auditing workflows, where maintaining visual fidelity during downsampling is critical for model accuracy.

## 📂 Overview 
The tool automates the resizing of large image datasets while preserving aspect ratios and utilizing advanced resampling filters to prevent data loss.

## 🛠️ Key Features
* **LANCZOS Resampling**: Employs high-quality filters to ensure that even downscaled images retain enough sharpness for AI vision tasks. 
* **Data Integrity Logic**: Mathematically calculates height to prevent image distortion. 
* **Observability**: Simultaneous output to a persistent local log file and the terminal via StreamHandler. 
* **Fault Tolerance**: Isolated execution blocks ensure that one corrupt image won't terminate a batch of thousands. 
* **Externalized Configuration**: Managed via config.toml, allowing parameters to be changed without touching the source code. 

## ⚙️ Configuration (`config.toml`) 
The script expects a configuration file located in the parent directory. Below is the required structure:

```ini
[paths]
input_dir = "data/raw_images"
output_dir = "data/processed_images"
log_file = "logs/resizer.log"

[resize]
new_width = 1024
```

## 🚀 Processing Workflow 
The script follows a 4-step execution model: 
* **Initialization**: Sets up the logging environment (File + Console)
* **Config Resolution**: Parses the TOML file for input/output paths and target width 
* **Validation**: Checks for directory existence and filters for supported formats (.png, .jpg, .jpeg, .webp) 
* **Batch Execution**: Iterates through files, applies the LANCZOS filter, and saves optimized versions at 85% quality 

## 📊 Error Handling & Severity

Level | Scenario | Action
-- | -- | --
CRITICAL | config.toml missing | Script terminates immediately.
ERROR | Inaccessible input directory | Script logs the error and exits.
ERROR | Corrupt image file | Logs specific file failure and continues to next image.
INFO | Successful resize | Logs file completion and increments success counter.

## 💻 Installation & Usage

1. Prerequisites:
   * Python 3.11 or higher
   * Pillow library: pip install pillow

2. Execution: 

```bash
python batch_resizer.py
```


