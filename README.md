Studying Spotify Streams: Exploring Explicit Content and Artist Popularity on Spotify

A Data Science Project for DSC 80 at UC San Diego

**By: Mia Jin**

## Introduction

Music has become an integral part of many people's everyday lives. As someone who frequently listens to music on Spotify, I have always found it interesting to see which songs and artists become popular, especially with the annual release of Spotify Wrapped. This sparked my curiosity about what characteristics may contribute to a track's popularity and whether these characteristics have different associations with popularity depending on how well-known an artist is.

**Research Question: Does the difference in average track popularity between explicit and non-explicit songs vary between more-popular and less-popular artists on Spotify?**

Understanding this relationship may provide insight into how track characteristics and an artist's established popularity are associated with listener engagement. This information may be interesting to listeners, artists, and individuals working within the music industry.

To conduct my analysis, I used two Spotify datasets:

- `music_tracks.csv`, containing 114,000 track observations across 114 genres.
- `artists.csv`, containing 1,162,095 artist records.

To narrow the scope of my analysis while maintaining musical diversity, I selected five genres: pop, hip-hop, rock, classical, and electronic. These genres differ in their musical characteristics, audiences, and use of explicit content.

After filtering, cleaning, and merging the datasets, my final dataset consisted of **4,799 track observations**.

The following columns are most relevant to my research question:

| Column | Description |
| --- | --- |
| `popularity` | Track popularity score ranging from 0 to 100, based on the number and recency of plays. |
| `explicit` | Boolean value indicating whether a track contains explicit content. |
| `artist_popularity` | Artist popularity score ranging from 0 to 100. |
| `artist_followers` | Number of followers associated with an artist on Spotify. |
| `track_genre` | Genre associated with the track. |
| `primary_artist` | The first listed artist associated with a track, extracted during data cleaning. |
| `artist_popularity_group` | Classification of an artist as More Popular or Less Popular based on the median popularity score across unique matched artists. |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

### Univariate Analysis

### Bivariate Analysis

### Interesting Aggregates

## Assessment of Missingness

### NMAR Analysis

### Missingness Dependency

## Hypothesis Testing

## Framing a Prediction Problem
