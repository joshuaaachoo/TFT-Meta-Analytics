# Teamfight Tactics (TFT) Match Analytics & Win Predictor

## Overview
This repository contains a Python data pipeline and machine learning model that analyzes Challenger-level Teamfight Tactics (TFT) matches. It pulls data directly from the Riot Games API to identify optimal item builds and predict match outcomes based on board state.

## Tech Stack
* **Languages:** Python (Pandas, Numpy, RegEx)
* **Data Engineering:** REST API integration, JSON flattening
* **Machine Learning:** Scikit-Learn (Random Forest)
* **Visualization:** Seaborn, Matplotlib

## Core Features

**1. Match Data Extraction (ETL)**

The script iterates through a list of top NA Challenger players, uses the Riot API, and parses through the nested JSON data. It cleans the data and displays champions, their star levels, and equipped items into a clean Pandas DataFrame.

**2. Legacy ID Mapping**

The Riot API still uses outdated internal IDs for many current items (for example, reporting "Giant Slayer" as "MadredsBloodrazor"). The pipeline includes a translation dictionary to standardize these strings and an allowlist to filter out these items before running any calculations.

**3. Item Placement Deltas**

To find the actual Best-in-Slot (BiS) items for any given champion, the script calculates a placement Delta: 
`Average Placement (Unit + Specific Item) - Baseline Average Placement (Unit)`
A minimum pick-rate threshold of 15% is applied to the data to filter out "win-more" anomalies, ensuring that the recommended items are statistically significant.

**4. Win Prediction Model**

The project includes a Random Forest Classifier built to predict whether a final board state will secure a Top 4 finish. 
* The `Placement` target variable is dropped during training to prevent data leakage.
* The model was tuned using a 60/20/20 Train/Validation/Test split to identify and prevent overfitting, resulting in an unbiased test accuracy of roughly 81%.

## Note on Survivorship Bias

In auto-battlers, end-of-game economic features like `Level` and `Gold_Left` carry heavy survivorship bias. While the model correctly identifies `Level` as a strong predictor of a Top 4 finish, this is technically a leaky feature. Players don't place Top 4 purely because they hit Level 9; they hit Level 9 because they survived long enough to generate the required gold. Future iterations of this project will use the Match Timeline API to evaluate board snapshots at specific early-game rounds (e.g., Stage 4-2) to bypass this bias.

## How to Run Locally

1. Clone this repository.
2. The raw data is already extracted and saved in `tft_items_master.csv`, so you do not need an active Riot Developer Key to run the analytics.
3. Open `TFT_Project.ipynb` in your preferred notebook environment and run the cells.