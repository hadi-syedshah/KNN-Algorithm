# K-Nearest Neighbors (KNN) Classification Project

This project demonstrates the implementation of the K-Nearest Neighbors algorithm for predicting student performance based on study and sleep hours. It includes both a custom implementation and a scikit-learn based implementation.

## Project Structure

- `scratch.py`: Custom implementation of KNN algorithm from scratch
- `sklearm.py`: Implementation using scikit-learn's KNN classifier
- `.gitattributes`: Git configuration file

## Features

- Dataset visualization using matplotlib
- Student performance prediction based on:
  - Study hours
  - Sleep hours
- Two implementations:
  1. Custom KNN implementation with:
     - Euclidean distance calculation
     - K-nearest neighbors voting
     - Custom accuracy calculation
  2. Scikit-learn implementation with:
     - Built-in KNeighborsClassifier
     - Train-test split functionality
     - Accuracy metrics

## Requirements

- Python 3.x
- pandas
- matplotlib
- scikit-learn (for `sklearm.py`)
- collections
- math (for custom implementation)

## Usage

### Custom Implementation
```python
python scratch.py
```
- Loads sample student data
- Visualizes the dataset
- Splits data into training and test sets
- Predicts student performance
- Allows input of new student data for prediction

### Scikit-learn Implementation
```python
python sklearm.py
```
- Uses scikit-learn's KNN classifier
- Includes data visualization
- Performs model training and evaluation
- Supports prediction for new students

## Dataset

The project uses a sample dataset with the following features:
- Study Hours: 1-10 hours
- Sleep Hours: 4-9 hours
- Result: Pass/Fail

## Performance

Both implementations include:
- Model accuracy evaluation
- Visual representation of the data
- Prediction capabilities for new data points

## Contributing

Feel free to fork this repository and submit pull requests to contribute to this project.

