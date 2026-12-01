# Yumetrics

**Deep Learning-Based Fast Food Detection for Web-Based Calorie Estimation**

Yumetrics is a web application that recognizes fast food from a photo and estimates its calories. A ResNet34 model built with PyTorch classifies the image into one of five categories (burger, donut, fries, pizza, and taco), and a Flask backend returns the result with a calorie estimate based on the USDA Food and Nutrient Database for Dietary Studies (FNDDS) 2021–2023.

## Features

- Upload or drag and drop a food photo and get the predicted food, calories, and confidence score
- Low-confidence predictions (below 55%) are reported as not recognized
- Browse FNDDS items for each food, with search and sorting
- Create an account, log in, edit your profile, and change your password
- Review your scan history, delete single entries, or clear it entirely
- Responsive layout for desktop and mobile

## Tech Stack

| Layer | Technology |
| --- | --- |
| Model | PyTorch, TorchVision (ResNet34) |
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Nutrition data | USDA FNDDS 2021–2023 |

## Model

| Item | Detail |
| --- | --- |
| Architecture | ResNet34 pretrained on ImageNet |
| Classifier head | Dropout (0.3) and Linear (512 to 5) |
| Split | 76% training (7,293), 17% validation (1,618), 7% testing (707) |
| Dataset preprocessing | Auto-orientation and stretch resize to 224 × 224 |
| Training augmentation | Random resized crop, horizontal and vertical flip, rotation up to 15°, color jitter |
| Evaluation preprocessing | Resize to 256, center crop to 224 × 224, ImageNet normalization |

### Training

Training runs in two phases. The new classifier head is first trained alone for 5 epochs with Adam (learning rate 0.001) while the backbone is frozen. `layer3`, `layer4`, and the head are then fine-tuned with AdamW (learning rate 0.0001, weight decay 0.0001). Both phases use cosine annealing, a batch size of 32, and cross-entropy loss with label smoothing of 0.1. Training is capped at 50 epochs with early stopping (patience of 10), and the model with the highest validation accuracy is kept.

### Dataset

The images come from the [Fast Food Classification Dataset V2](https://www.kaggle.com/datasets/utkarshsaxenadn/fast-food-classification-dataset) on Kaggle. Only the five food classes used in this project were selected, and duplicate images were removed, resulting in 9,618 images.

### Results

The model reaches **94.91% accuracy** on the test set of 707 images, which was not used for training or model selection. Its best validation accuracy was 96.23%.

| Food | Validation accuracy | Test accuracy | Test images |
| --- | --- | --- | --- |
| Burger | 96.6% | 88.3% | 154 |
| Donut | 98.6% | 97.9% | 192 |
| Fries | 92.4% | 95.7% | 70 |
| Pizza | 94.9% | 96.9% | 195 |
| Taco | 98.5% | 94.8% | 96 |
| **Overall** | **96.23%** | **94.91%** | **707** |

## Calorie Estimation

Each food is mapped to the average energy value of its FNDDS category.

| Food | Average energy (kcal per 100 g) |
| --- | --- |
| Burger | 280.13 |
| Donut | 412.54 |
| Fries | 220.25 |
| Pizza | 264.02 |
| Taco | 210.81 |

These figures are general estimates. They do not account for portion size, ingredients, or preparation method.

## Project Structure

```
Yumetrics/
├── app.py              # Flask application: pages, API, and inference
├── requirements.txt    # Python dependencies
├── resnet_model.pth    # Trained ResNet34 weights
├── README.md
├── templates/
│   └── index.html      # Web interface
├── static/
│   └── img/            # Website images
└── instance/
    └── history.db      # Local database (not included in the repository)
```

## Getting Started

### Prerequisites

- Python 3.13 (tested with 3.13.5)
- The trained model file `resnet_model.pth` in the same folder as `app.py`

### Installation

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS or Linux
source venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Run the Application

The app reads the `SECRET_KEY` environment variable to sign login sessions, so set it before starting the server.

macOS or Linux:

```bash
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
python app.py
```

Windows (PowerShell):

```powershell
$env:SECRET_KEY = python -c "import secrets; print(secrets.token_hex(32))"
python app.py
```

Then open http://localhost:5000 in your browser. These commands create a new key on each run, which signs out existing sessions. Reuse the same value to stay logged in after a restart.

## API Endpoints

### Prediction

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/predict` | Main prediction |
| POST | `/api/predict-debug` | Prediction with all class probabilities (used by the web interface) |
| GET | `/api/health` | Health check |
| GET | `/api/debug` | Model and preprocessing information |

Example request:

```bash
curl -F "image=@burger.jpg" http://localhost:5000/api/predict
```

Example response:

```json
{
  "class": "burger",
  "confidence": 0.962,
  "predicted_idx": 0,
  "calorie": 280
}
```

### Account

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/signup` | Create an account |
| POST | `/api/auth/login` | Log in |
| POST | `/api/auth/logout` | Log out |
| GET | `/api/auth/me` | Get the current user |
| PUT | `/api/auth/update` | Update the profile |
| PUT | `/api/auth/change-password` | Change the password |

### History

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/history` | List saved scans |
| DELETE | `/api/history/<id>` | Delete one scan |
| DELETE | `/api/history` | Clear all scans |

## Configuration

The main settings are defined in `app.py`:

```python
NUM_CLASSES = 5
IMGSZ = 224
CLASS_NAMES = ['burger', 'donut', 'fries', 'pizza', 'taco']
MODEL_PATH = "resnet_model.pth"
```

`CLASS_NAMES` must stay in alphabetical order to match the class indices used during training.

## Credits

- Image dataset: [Fast Food Classification Dataset V2](https://www.kaggle.com/datasets/utkarshsaxenadn/fast-food-classification-dataset) by utkarshsaxenadn on Kaggle, licensed under [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/)
- Nutrition data: USDA Food and Nutrient Database for Dietary Studies (FNDDS) 2021–2023
- Model architecture: ResNet34 from TorchVision
- Website photos: [Unsplash](https://unsplash.com)
