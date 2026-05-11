# Aurora Borealis Detection Using Deep Learning

## 📌 Problem Statement
Identifying the Aurora Borealis in night sky imagery can be challenging due to light pollution, cloud cover, and varying geographic visibility. This project leverages computer vision and deep learning to automate the detection of the Aurora Borealis using live skycamera data from various cities in Maine. 

The primary use-case includes analyzing a live feed from skycameras local to Bethel, Maine, and automatically delivering an alert (email) whenever an Aurora is visible.

## 🛠️ Tech Stack
- **Deep Learning Framework:** TensorFlow / Keras (CNNs)
- **Language:** Python
- **Data Source:** Maine Skycameras (Bethel, ME)

## 🧠 Model Architecture & Training
This binary classification model was originally trained on sky images categorized into "Aurora" and "No Aurora." 
- **Iterative Refinement:** After initial training, the model's mistakes (false positives/negatives) were manually flagged. These edge-cases were fed back into the training pipeline to vastly improve real-world robustness.
- **Results:** Following these iterative improvements, the most recent model achieves **~99% accuracy** on the test dataset.

## 🚀 Usage

### 1. Training the Model
To re-train the model or fine-tune it with new image data, use the main CNN training script:
```bash
python "EditCNN (2).py"
```

### 2. Live Feed & Alerts
To run the live detection pipeline which continuously monitors the skycamera feed:
```bash
python LiveFeedGould.py
```
*(Ensure that your alert integrations are properly configured in the script before running the live feed).*
