# MASLK — Dataset Collection & Preprocessing

MASLK is an AI-powered study environment that uses computer vision
to help students recognize distractions and stay focused while studying.

My team and I developed MASLK as our capstone project for the Samsung
Innovation Campus Artificial Intelligence Program in partnership with Misk.

This repository contains the dataset preparation scripts and exploratory
data analysis used during the development of MASLK.

## My Contribution

I was responsible for researching, sourcing, and preprocessing five
datasets to support the project's computer vision models.

Since no single dataset covered everything we needed, I selected
datasets that addressed different aspects of student behavior,
including attention, engagement, phone usage, and drowsiness.

## Datasets

| Dataset | Data Type | Purpose |
|---------|-----------|---------|
| [Students Attention Detection](https://data.mendeley.com/datasets/smzggbnkd2/3) | Tabular features | Attention and gaze analysis |
| [FPI-Det](https://github.com/KvCgRv/FPI-Det) | Images and annotations | Face-phone interaction detection |
| [DAiSEE](https://people.iith.ac.in/vineethnb/resources/daisee/) | Videos | Student engagement analysis |
| [UTA-RLDD](https://sites.google.com/view/utarldd/home) | Videos | Drowsiness detection |
| [MRL Eye](https://mrl.cs.vsb.cz/eyedataset.html) | Images | Eye-state classification |

## Data Preprocessing

Each dataset required a different approach depending on its
format and intended use. I wrote Python scripts to automate
repetitive tasks and prepare the data for model development.

The preprocessing steps included:

- Removing duplicate, corrupted, and irrelevant images
- Extracting frames from videos using FFmpeg
- Resizing and organizing images
- Checking for missing values and invalid data
- Cleaning and validating YOLO bounding box annotations
- Converting annotation formats
- Checking class distributions and balancing datasets
- Preparing training, validation, and testing splits

## Repository Structure

| Directory | Description |
|-----------|-------------|
| `attention/` | Attention dataset cleaning and validation |
| `daisee/` | Video frame extraction and engagement labeling |
| `mrl_eyes/` | Eye-image scanning and data preparation |
| `rldd/` | Drowsiness dataset processing and frame extraction |
| `yolo_dataset/` | Object detection dataset and annotation cleaning |
| `eda/` | Exploratory data analysis and findings |

## Exploratory Data Analysis

The exploratory analysis examines class distributions,
data quality, potential data leakage, and inconsistencies
across the datasets.

- [EDA Notebook](eda/Maslak_EDA.ipynb)
- [Analysis and Findings](eda/README.md)

## Tools & Technologies

- Python
- Pandas
- NumPy
- FFmpeg
- Jupyter Notebook
- Google Colab

## Data Availability

The raw datasets and cleaned CSV files are excluded from
the current version of this repository.

To reproduce the preprocessing steps, download the datasets
from their original sources and follow their respective
licensing and usage terms.

The EDA notebook requires the following locally prepared files:

- `attention/attention_v3_clean.csv`
- `daisee/frames_labeled.csv`
- `mrl_eyes/mrl_clean.csv`
- `rldd/rldd_frames.csv`

Run the corresponding preprocessing scripts from their dataset
directories to generate these files. Set `EDA_REPO_DIR` to the
project directory containing the prepared files before running
the notebook.

## Limitations

One challenge was finding datasets that accurately reflected
real studying conditions. Looking away from a screen or closing
one's eyes does not necessarily mean a student is distracted.

These behaviors should be treated as possible indicators of
distraction, with further evaluation needed in real study
environments.

## Contributors

| Contributor | Contribution |
|-------------|--------------|
| [Hussah Alhowidi](https://github.com/heshay) | Dataset research, collection, cleaning, and preprocessing |
| [Shog7777](https://github.com/Shog7777) | Exploratory data analysis and statistical findings |

## Project Details

- **Program:** Samsung Innovation Campus
- **Partner:** Misk
- **Track:** Artificial Intelligence
- **Year:** 2026
