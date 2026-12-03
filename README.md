Studying Spotify Streams: Exploring Explicit Content and Artist Popularity on Spotify

**Authors: Mia Jin**

## Overview
This data science project, conducted at UC San Diego for DSC 80, focuses on exploring the relationship between explicit content and track popularity, and whether this relationship differs between more-popular and less-popular artists on Spotify.

## Introduction
Music has become an integral part of many people's everyday lives. According to ifpi.org, an average individual spend 20.7 hours listening to music weekly. As someone who frequently listens to music on Spotify, I have always found it interesting to see which songs and artists become popular, especially with the annual release of Spotify Wrapped. This sparked my curiosity about what characteristics may contribute to a track's popularity. In particular, I wanted to investigate whether explicit content has a different association with track popularity depending on how popular an artist is.

**Research Question: Does the difference in average track popularity between explicit and non-explicit songs vary between more-popular and less-popular artists on Spotify?**

To investigate this question, I utilized two Spotify datasets, `music_tracks.csv` and `artists.csv`, which contain information about individual tracks and artists on Spotify.

The first dataset, `music_tracks.csv`, contains 114,000 observations across 114 different music genres. The columns containing track information are described below.

| Column | Description |
| --- | --- |
| `track_id` | Unique Spotify track identifier |
| `artists` | Artist(s) associated with the track |
| `album_name` | Name of the album containing the track |
| `track_name` | Name of the track |
| `popularity` | Track popularity score from 0 to 100, based on the number and recency of plays |
| `duration_ms` | Duration of the track in milliseconds |
| `release_date` | Date the track was released |
| `explicit` | Whether the track contains explicit content |
| `danceability` | How suitable a track is for dancing |
| `energy` | Measure of the track's intensity and activity |
| `key` | Musical key of the track |
| `loudness` | Overall loudness of the track in decibels |
| `mode` | Whether the track is in a major or minor mode |
| `speechiness` | Measure of the presence of spoken words |
| `acousticness` | Measure of whether the track is acoustic |
| `instrumentalness` | Measure of whether the track contains vocals, with higher values indicating fewer vocals |
| `liveness` | Measure of the presence of a live audience |
| `valence` | Measure of the musical positivity conveyed by a track |
| `tempo` | Estimated tempo of the track in beats per minute |
| `time_signature` | Estimated musical time signature of the track |
| `track_genre` | Genre associated with the track |

The second dataset, `artists.csv`, contains 1,162,095 artist records, with each observation containing information about an artist on Spotify. The columns it includes are:

| Column | Description |
| --- | --- |
| `id` | Unique Spotify artist identifier |
| `name` | Name of the artist |
| `followers` | Number of followers the artist has on Spotify |
| `popularity` | Artist popularity score ranging from 0 to 100 |
| `genres` | List of genres associated with the artist |

To narrow the scope of my analysis while maintaining a diverse selection of music, I selected five genres: pop, hip-hop, rock, classical, and electronic. All five genres differ in their musical characteristics, audiences, and use of explicit content. By selecting these five genres, I wanted to avoid limiting my analysis to music with similar characteristics. After filtering, removing duplicate tracks, and merging the two datasets, my cleaned dataset consists of 4,799 observations.

To facilitate my investigation, I created the `primary_artist` column to identify the first listed artist associated with each track and the `artist_popularity_group` column to distinguish between higher- and lower-popularity artists based on the median artist popularity score across unique matched artists.

The columns that are most relevant to my research question are `popularity`, which represents a track's popularity score on a scale from 0 to 100; `explicit`, which indicates whether a track contains explicit content; `artist_popularity`, which represents an artist's popularity score on a scale from 0 to 100; `artist_followers`, which represents the number of followers an artist has on Spotify; and `track_genre`, which identifies the genre associated with each track. Additionally, the newly created `artist_popularity_group` column will allow me to compare the relationship between explicit content and track popularity across the two artist popularity groups.

By seeking an answer to my research question, I hope to gain a better understanding of how the characteristics of a track and an artist's established popularity relate to listener preferences. This information could be particularly interesting to emerging artists, as it can provide insight into whether certain track characteristics are associated with popularity. 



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
