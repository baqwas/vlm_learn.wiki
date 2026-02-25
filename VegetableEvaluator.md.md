# Evaluator 
The Evaluator is a specialized quality-assurance and triage utility designed for automated dataset curation. By leveraging SigLIP (Sigmoid Language-Image Pre-training), it validates the contents of an image dataset against a list of target labels, physically isolating low-confidence data to ensure the integrity of AI training pipelines.

## Overview 
This tool acts as a "Confidence Guardrail," preventing mislabeled or ambiguous visual data from contaminating downstream VLM (Vision-Language Model) training sets.


## 🛠️ Key Features
* **Sigmoid Similarity Scoring**: Unlike traditional Softmax-based models, this utilizes SigLIP’s sigmoid activation to calculate independent probability scores for each image-label pair.
* **Automated Triage** (Quarantine): Implements a physical file-system move; any image falling below the user-defined threshold is relocated to a quarantine_dir for human review.
* **Summary Reporting**: Upon completion, the script generates a comprehensive breakdown of total scans, quarantine rates, and a categorical percentage-based tally of successful identifications.
* **Persistence & Auditability**: Every triage decision—including specific confidence scores—is recorded in a local log file for post-hoc verification.
* **Robust Fault Tolerance**: Wrapped in torch.no_grad() to ensure memory stability during massive batch operations and protected by error handling to prevent session crashes from corrupt binaries.

## ⚙️ Configuration (`config.toml`)
The evaluator is controlled via an external configuration file to allow for non-developer adjustments to the model's strictness. 

```ini
[paths]
output_dir = "data/processed_images"
quarantine_dir = "data/quarantine"
log_file = "logs/evaluator.log"

[model]
name = "google/siglip-so400m-patch14-384"
threshold = 0.35

[labels]
vegetables = ["broccoli", "carrot", "bell pepper", "tomato", "spinach"]
```

## 🚀 Processing Workflow
The script executes a five-stage automated pipeline:
1. **Initialization**: Configures persistent logging and validates the local directory structure.
2. **Model Loading**: Ingests Google SigLIP weights and processors via the Transformers library.
3. **Inference**: Iterates through the dataset, calculating the probability that an image matches any of the provided vegetable labels.
4. **Triage**:
     * _MATCH_: If the confidence meets the threshold, the result is tallied and kept in the output directory.
     * _UNCERTAIN_: If below threshold, the file is moved to quarantine.
5. **Analytics**: Generates a final report with category breakdowns and success percentages.

## 📊 Error Handling & Triage Strategy

Severity | Scenario | System Response
-- | -- | --
CRITICAL | Model weight load failure | Script terminates immediately.
ERROR | Corrupt image binary | Logs specific error and skips to the next file.
WARNING | Low confidence score | File is moved to quarantine; logged as UNCERTAIN.
INFO | High confidence match | File remains in output; logged as MATCH.

## 💻 Prerequisites
* Python 3.11+
* transformers, torch, Pillow, shutil

> 🏎️ Hardware Performance Tip (2026)