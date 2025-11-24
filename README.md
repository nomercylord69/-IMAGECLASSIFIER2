

# 🚗 Parking Spot Occupancy Classifier

This project trains a **Support Vector Machine (SVC)** classifier using scikit-learn to determine the occupancy of a parking spot image, classifying it as either **'empty'** or **'not\_empty'**. The resulting model is saved for later use in a parking counter or monitoring system.

## ⚙️ Prerequisites

  * Python 3.x
  * The following Python libraries:
      * `scikit-learn`
      * `numpy`
      * `scikit-image`
      * `pickle`

You can install the necessary packages using pip:

```bash
pip install scikit-learn numpy scikit-image
```

## 📂 Project Structure

The project relies on a specific directory structure for the training data:

```
.
├── train_classifier.py  # The main training script
├── model.p              # The trained SVC model (generated after running the script)
└── clf-data/            # The directory containing training images
    ├── empty/           # Images of empty parking spots
    │   ├── img_001.jpg
    │   └── ...
    └── not_empty/       # Images of occupied parking spots
        ├── img_001.jpg
        └── ...
```

The script expects the data directory to be located at the path specified in the code: `/home/phillip/Desktop/todays_tutorial/19_parking_car_counter/code/clf-data`. **You will need to update the `input_dir` variable in `train_classifier.py`** to match the path on your system.

## 🚀 Usage

### 1\. Prepare Data

Place your training images for empty and occupied parking spots into the respective subdirectories within the data folder (`clf-data/empty` and `clf-data/not_empty`).

### 2\. Run the Training Script

Execute the Python script:

```bash
python train_classifier.py
```

### 3\. Output

The script performs the following actions:

  * **Loads and Pre-processes** the images (resizing them to $15 \times 15$ pixels and flattening them).
  * **Splits** the data into training and testing sets (80% training, 20% testing).
  * Performs **Grid Search with Cross-Validation** to find the best hyperparameters (`C` and `gamma`) for the SVC model.
  * **Tests** the best model's performance on the test set.
  * Prints the final **classification accuracy**.

The best trained model will be saved as `model.p` in the project root directory.

## 📊 Training Details

The classifier uses an **SVC (Support Vector Classifier)**. **GridSearchCV** is used to find the optimal hyperparameters from the following search space:

| Parameter | Values Searched |
| :--- | :--- |
| `gamma` (Kernel coefficient) | `[0.01, 0.001, 0.0001]` |
| `C` (Regularization parameter) | `[1, 10, 100, 1000]` |

The optimal model is then used to predict the test set, and its **accuracy score** is reported to evaluate performance.

