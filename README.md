# Federated-Learning-for-Wireless-Edge-Caching
# Federated Learning-Based Personalized Content Caching in Wireless Edge Networks

## Overview

This project implements a federated learning-based framework for personalized content caching in wireless edge networks. It combines geographic user clustering, Variational Autoencoders (VAEs), Federated Averaging (FedAvg), and optimization-based cache placement to learn content preferences across distributed base stations.

The framework aims to improve cache efficiency and reduce content retrieval latency while allowing base stations to collaboratively learn user preferences without directly sharing their local training data.

## Objectives

- Cluster geographically distributed users into groups representing different base stations.
- Learn user content preferences using a Variational Autoencoder (VAE).
- Apply Federated Averaging (FedAvg) to learn global and base-station-specific preference patterns.
- Predict content popularity at individual base stations.
- Optimize content placement across distributed caches using Mixed-Integer Linear Programming (MILP).
- Evaluate cache efficiency against oracle and random caching baselines.

## Methodology

### 1. Geographic User Clustering

Users are grouped into clusters using their latitude and longitude coordinates. K-Means clustering is used to represent geographically distributed user groups connected to different base stations.

### 2. User Preference Modeling Using VAE

A Variational Autoencoder is implemented to learn latent representations of user preferences from movie-rating interactions.

The model consists of:
- An encoder with a 64-unit hidden layer.
- Latent representation with dimension 10.
- A decoder that reconstructs user preference vectors.

### 3. Federated Learning Using FedAvg

TensorFlow Federated is used to implement a customized Federated Averaging process.

Each base station trains a local VAE using its user data. Local model parameters are aggregated at the server to obtain a global model, while local models capture base-station-specific preferences.

### 4. Content Popularity Prediction

The trained global and local VAE models generate user preference samples from a latent Gaussian distribution. These generated preferences are used to estimate:

- Global content popularity.
- Base-station-specific content popularity.

### 5. Optimization-Based Cache Placement

A Mixed-Integer Linear Programming (MILP) formulation is developed using PuLP.

The optimization considers:
- Global and local content popularity.
- Cache capacity constraints.
- Connectivity between base stations.
- Content retrieval latency.
- Content placement and retrieval decisions.

The objective is to maximize the popularity-weighted content placement while satisfying cache and retrieval constraints.

## Simulation Parameters

| Parameter | Value |
|---|---:|
| Number of base stations (N) | 10 |
| Number of contents (C) | 3000 |
| Federated learning rounds (R) | 10 |
| VAE latent dimension | 10 |
| Cache capacity per base station | 500 |
| Bandwidth | 20 MHz |
| Content size | 4 Mb |
| Maximum retrieval latency | 1 second |
| Path-loss exponent | 3.5 |

## Performance Evaluation

The framework evaluates cache efficiency using:

- **Oracle Caching:** Reference performance based on the most popular content in the test data.
- **Random Caching:** Baseline obtained by randomly selecting cached content.
- **Proposed Caching:** Performance of the federated learning-based popularity prediction and optimized cache placement framework.

The implementation also records:
- Cache placement decisions.
- Content retrieval locations.
- Content retrieval latency.
- Optimization computation time.

## Technologies Used

- Python
- TensorFlow
- TensorFlow Federated
- Keras
- NumPy
- Pandas
- Scikit-learn
- PuLP
- Matplotlib
- Seaborn
- GeoPy

## Dataset Requirements

The implementation uses:

- **MovieLens ratings:** Movie-rating interaction data from `ratings.dat`.
- **User geographic information:** `updated_users.csv`, containing user IDs and geographic coordinates (`Latitude` and `Longitude`).

The datasets are expected to be available locally before running the implementation. Please ensure that you have permission to redistribute any dataset files before uploading them to this repository.

## Execution

1. Clone this repository.
2. Install the required Python dependencies.
3. Place `ratings.dat` and `updated_users.csv` in the working directory.
4. Run the Python notebook or script.
5. The implementation performs user clustering, federated training, popularity prediction, and cache optimization.
6. The resulting cache placement and performance metrics are exported to an Excel file.

## Research Focus

This project explores the integration of federated learning and optimization techniques for personalized content caching in wireless edge networks. It investigates how collaborative learning of user preferences across distributed base stations can support more effective content placement and improve cache efficiency under storage and latency constraints.

## Future Scope

- Explore alternative federated learning algorithms and aggregation strategies.
- Investigate communication-efficient federated training.
- Incorporate dynamic user mobility and changing content preferences.
- Extend the cache placement formulation to time-varying wireless networks.
- Evaluate robustness under heterogeneous user distributions and network conditions.
