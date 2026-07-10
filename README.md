# Individual Project: Image Segmentation

This repository contains an individual image segmentation project based on the ADE20K dataset.

The project uses a custom U-Net model to segment the following four object classes:

- Person
- Car
- Book
- Airplane

All other object categories are treated as background.

## Project Overview

The notebook covers the complete image segmentation workflow:

1. Loading images and COCO-format annotations
2. Exploring the dataset
3. Generating semantic segmentation masks
4. Resizing and normalising images
5. Applying data augmentation
6. Building and training a custom U-Net model
7. Evaluating the model using Pixel Accuracy, Mean IoU and Dice Score
8. Visualising validation predictions
9. Predicting masks for three unseen test images

## Repository Contents

- `Assignment_2_Individual_project_Image_segmentation_25_.ipynb`  
  Google Colab notebook containing the complete implementation.

- `Image Segmentation Report.pdf`  
  Final project report.

- `LICENSE`  
  MIT licence for this repository.

## Dataset

The project uses the ADE20K image segmentation dataset supplied for the assignment.

Dataset split:

- 350 training images
- 350 validation images
- 30 unseen test images

The training and validation folders include COCO-format annotation files. The test images do not include ground-truth masks, so they are evaluated visually.

The dataset is not included in this repository because of its size. Before running the notebook, upload the dataset to Google Colab and update the dataset path if required.


## Target Class Mapping

| Pixel value | Class |
|------------:|-------|
| 0 | Background |
| 1 | Person |
| 2 | Car |
| 3 | Book |
| 4 | Airplane |

## Model

The project uses a custom U-Net architecture built with TensorFlow and Keras.

Main features:

- Encoder-decoder structure
- Skip connections
- Batch normalisation
- Dropout
- Adam optimiser
- Weighted sparse categorical cross-entropy
- Early stopping
- ReduceLROnPlateau

Input images and masks are resized to `256 × 256` pixels.

## Data Augmentation

The training pipeline applies:

- Random horizontal flipping
- Random brightness adjustment
- Random contrast adjustment

These transformations increase variation in the training data while preserving the segmentation labels.

## Final Evaluation Results

| Metric | Result |
|--------|-------:|
| Pixel Accuracy | 91.57% |
| Mean IoU | 0.2859 |
| Mean Dice Score | 0.3547 |

### Per-Class Results

| Class | IoU | Dice Score |
|-------|----:|-----------:|
| Background | 0.9161 | 0.9562 |
| Person | 0.2510 | 0.4013 |
| Car | 0.2619 | 0.4151 |
| Book | 0.0004 | 0.0008 |
| Airplane | 0.0000 | 0.0000 |

The high pixel accuracy is mainly influenced by the large number of background pixels. Person and car achieved better segmentation results than book and airplane because the dataset contained more examples of these classes.

## How to Run

1. Open the notebook in Google Colab.
2. Upload or mount the ADE20K assignment dataset.
3. Check and update `DATASET_PATH`.
4. Run the notebook cells in order.
5. Wait for model training to finish.
6. Review the evaluation metrics and prediction figures.

## Limitations

The dataset is strongly imbalanced. Person and car occur more frequently than book and airplane. As a result, the model performs better on the common classes and struggles with the rare classes.

The unseen test images do not include ground-truth masks. Therefore, IoU and Dice Score cannot be calculated for them, and their predictions are evaluated visually.

## Possible Improvements

Future improvements could include:

- Collecting more book and airplane examples
- Using stronger class-balancing methods
- Trying Dice Loss or Focal Loss
- Using a pre-trained encoder
- Comparing U-Net with another segmentation model

## Author

Deepak Raj Manickam

## Licence

This project is available under the MIT Licence.
