# Object Detector 
This script is a cutting-edge multimodal inference script designed to perform high-precision object localization within grocery environments. Utilizing the Qwen3-VL Vision-Language Model (VLM), the system identifies specific items (such as vegetables) and maps them to spatial coordinates for visual auditing. 

## 📂 Overview 
This utility is built for the ParkCircus Spatial Detection Engine, providing a bridge between unstructured VLM text responses and structured visual annotations.

## 🛠️ Key Features 
* **Multimodal Inference**: Processes both image and text prompts simultaneously to find specific targets defined in the configuration. 
* **Coordinate Normalization**: Maps the model's internal [0−1000] normalized coordinate system back to original image pixel dimensions (_W×H_) to ensure spatial accuracy. 
* **Regex-Based Parsing**: Uses resilient structured parsing to extract bounding box patterns ([_ymin,xmin,ymax,xmax_]) from model dialog. 
* **GPU/CPU Auto-Fallback**: Automatically detects CUDA availability and redirects to CPU inference if VRAM is insufficient, ensuring operation on various Ubuntu environments. 
* **Non-Destructive Persistence**: Saves annotated frames to a dedicated directory to prevent overwriting raw source data. 

## ⚙️ Configuration (`config.toml`) 
The script requires an external configuration file to manage model IDs and detection parameters.

```ini
[paths]
input_dir = "data/raw_frames"
annotated_dir = "data/annotated_output"
log_file = "logs/spatial_detector.log"

[model]
vlm_model_id = "Qwen/Qwen3-VL-7B-Instruct"

[detection]
target_items = ["bell peppers", "tomatoes", "broccoli"]
box_color = "lime"
thickness = 3
```

## 🚀 Processing Workflow
The detector operates through a 6-stage pipeline:
* **Environment Setup**: Validates hardware (GPU/CPU) and initializes the Qwen_Spatial_Audit logger.
* **Config Ingestion**: Loads target items and model identifiers from config.toml.
* **VLM Initialization**: Loads weights using bfloat16 precision for optimal performance on modern silicon.
* **Multimodal Inference**: Sends images and structured prompts to the model to generate spatial predictions.
* **Data Visualization**: Renders bounding boxes directly onto images using PIL.ImageDraw based on parsed coordinates.
* **Persistence**: Exports high-resolution annotated frames for human review.

## 📊 Error Handling & Resilience 

Level | Scenario | Action
-- | -- | --
CRITICAL | Model load failure | Script terminates; logs VLM ID error.
CRITICAL | Missing target items | Script terminates; logs config error.
ERROR | Regex Parsing Failure | Logs invalid response format and continues to the next frame.
ERROR | Inference Timeout | Logs specific image failure and clears VRAM for the next task.


> 🏎️ Hardware Performance Tip (2026)
## 📊 Error Handling &amp; Resilience</h3>
Level | Scenario | Action
-- | -- | --
CRITICAL | Model load failure | Script terminates; logs VLM ID error.
CRITICAL | Missing target items | Script terminates; logs config error.
ERROR | Regex Parsing Failure | Logs invalid response format and continues to the next frame.
ERROR | Inference Timeout | Logs specific image failure and clears VRAM for the next task.

> 🏎️ Hardware Performance Tip (2026)