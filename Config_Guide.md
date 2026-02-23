# **Config Guide: The Pipeline Backbone**

The `config.toml` file is the central configuration hub for the entire AI Data Integrity Pipeline. By centralizing paths, model IDs, and thresholds, we ensure that every script—from the initial resizer to the final video auditor—operates on a synchronized dataset.

### **The Role of TOML**

We use the **TOML (Tom's Obvious, Minimal Language)** format because it is human-readable and maps directly to Python dictionaries via the `tomllib` library.

---

## **Global Configuration Structure**

Below is the standard structure for your `config.toml`. Each section serves a specific set of scripts in the workflow.

### **1. Path Management (`[paths]`)**

These absolute and relative Ubuntu paths link the output of one script to the input of the next.

* **`input_dir`**: The raw data source for `batch_resizer.py` and `object_detector.py`.
* **`output_dir`**: The primary workspace. Resized images are saved here, and the `visual_quality_auditor.py` and `vegetable_evaluator.py` read from this directory.
* **`quarantine_dir`**: Flagged images from the `vegetable_evaluator.py` are moved here for review by the `quarantine_validator.py`.
* **`annotated_dir`**: Stores the output of the `object_detector.py` to avoid cluttering the raw data.
* **`log_file`**: A unified log path where every script records its "Audit Trail".

### **2. Model Definitions (`[model]`)**

This section controls which Vision-Language Models are loaded by the local engines.

* **`name`**: Typically points to the SigLIP model used for automated triage in `vegetable_evaluator.py`.
* **`vlm_model_id`**: Used by `object_detector.py` to fetch specific Qwen3 weights.
* **`vlm_video_model_id`**: Specific to `video_auditor.py` for temporal action reasoning.
* **`threshold`**: The mathematical "Confidence Guardrail" (e.g., `0.30`). If a classification score is lower, the data is quarantined.

### **3. Task-Specific Parameters**

* **`[labels]`**: Contains the `vegetables` list. This list is used by the Evaluator for classification and by the Validator to generate the human-interactive menu.
* **`[resize]`**: Defines the `new_width` for batch processing and the `display_size` used for the high-resolution human-in-the-loop previews.
* **`[vqa]`**: Sets the `temperature` and `system_prompt` for the `visual_quality_auditor.py` to ensure factual, non-creative reporting.
* **`[video]`**: Controls the `fps` (frames per second) for temporal sampling in `video_auditor.py`.

---

## **How the Scripts Use the Config**

All scripts follow a standardized "Context Ingestion" pattern:

```python
root_dir = Path(__file__).resolve().parent.parent
config_path = root_dir / "config.toml"

with open(config_path, "rb") as f:
    config = tomllib.load(f)

```

### **The Logic of the Links**

1. **Preparation**: `batch_resizer.py` reads `new_width` and saves to `output_dir`.
2. **Detection**: `object_detector.py` reads `target_items` and draws boxes in the `annotated_dir`.
3. **Validation**: `quarantine_validator.py` reads the `vegetables` labels to create a 1-9 numeric menu for the user.

---

**Maintaining the Config:** When adding a new vegetable category or changing a model version, you only need to update this single file to update the behavior of all six scripts across your Ubuntu environment.