# Spotify Song Clustering using K-Means

## Project Overview

This project uses **K-Means Clustering** to group Spotify songs based on their audio characteristics.

The goal is to discover hidden patterns in music data and automatically classify songs into different groups such as:

- Energetic songs
- Dance songs
- Calm acoustic songs
- Instrumental tracks
- High tempo songs

This project demonstrates the use of **Unsupervised Machine Learning** for music analytics.

---

## Dataset

Dataset used: Spotify Songs Dataset

The dataset contains various audio features extracted from Spotify tracks.

Features used in this project:

- Danceability
- Energy
- Loudness
- Speechiness
- Acousticness
- Instrumentalness
- Valence
- Tempo

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## Machine Learning Concepts Used:

### 1. Feature Scaling

Since features like tempo and loudness have different ranges, **StandardScaler** was used to normalize the data before clustering.

---

### 2. Elbow Method

The Elbow Method was used to determine the optimal number of clusters.

WCSS (Within Cluster Sum of Squares) was calculated for multiple values of K to identify the best cluster count visually.

The optimal number of clusters chosen was:

```text
K = 6
```

---

### 3. K-Means Clustering

K-Means Clustering was applied using:

- `n_clusters = 6`
- `init = 'k-means++'`

The algorithm grouped songs with similar audio characteristics into clusters.

---

## Project Workflow

1. Import libraries
2. Load Spotify dataset
3. Select important audio features
4. Apply feature scaling
5. Use Elbow Method to determine optimal K
6. Apply K-Means Clustering
7. Visualize clusters
8. Analyze cluster characteristics

---

## Cluster Visualization

Clusters were visualized using:

- Danceability
- Energy

The centroids of clusters were also plotted.

---

## Cluster Analysis

After clustering, average feature values of each cluster were analyzed to understand the characteristics of different song groups.

Examples:

- High energy + high danceability → Party / Workout songs
- High acousticness + low energy → Calm acoustic songs
- High instrumentalness → Instrumental music

---

## Results

The project successfully grouped Spotify songs into meaningful clusters based on musical properties.

This demonstrates how Machine Learning can identify hidden structures in music data without predefined labels.

---

## Future Improvements

Possible future improvements:

- PCA for better visualization
- Hierarchical Clustering comparison
- Song recommendation system
- Streamlit web application
- Playlist generation based on clusters

---

## Conclusion

This project demonstrates the practical application of **K-Means Clustering** in music analytics.

By using audio features from Spotify tracks, songs can be automatically grouped into meaningful categories using Unsupervised Learning techniques.

---

## Author

**Advait Sinha**