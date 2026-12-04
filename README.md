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

To make my analysis of the datasets more efficient and to ensure that the data was appropriate for answering my research question, I conducted the following data cleaning steps.

1. **Filter the music tracks dataset to include five selected genres.**

   I filtered the tracks dataset to only include specific genre: pop, hip-hop, rock, classical, and electronic. After filtering, I was left with 5,000 observations.

2. **Remove duplicate track IDs.**

   There were duplicate track IDs because they were recorded under multiple genres. I removed 201 duplicate observations and retained the first occurrence of each track ID to prevent the same track from being counted multiple times. This data cleaning step will cause tracks associated with multiple genres are represented by only one genre in my analysis.

3. **Remove the unnecessary index column.**

   I removed the `Unnamed: 0` column because it was an exported index from the original dataset and did not contain any meaningful information about the tracks.

4. **Create the `primary_artist` column.**

   Track dataset had certain tracks with multiple artists separated by a semicolon in the `artists` column. I separated the artist names and extracted the first named artist to represent the primary artist of each track. I also removed any leading or trailing whitespace from the artist names to make the merging process more consistent.

5. **Rename columns in the artists dataset.**

   I specified the columns in the artists dataset to distinguish artist and track information.  Both datasets contained a column named `popularity`.

   | Original Column | Renamed Column |
   | --- | --- |
   | `id` | `artist_id` |
   | `name` | `primary_artist` |
   | `popularity` | `artist_popularity` |
   | `followers` | `artist_followers` |
   | `genres` | `artist_genres` |

6. **Remove missing and duplicate artist names.**

   I removed records with missing artist names because they can't be matched with the tracks dataset. For artists with identical names, I kept the record with the highest number of followers. Removing duplicate name made merging more convenient, but this data cleaning method can cause incorrect matches to artists and tracks. 

7. **Left merge the music tracks and artists datasets on `primary_artist`.**

   I performed a left merge to associate each track with its corresponding artist information while retaining all observations from the filtered music tracks dataset. Of the 4,799 track observations, 4,730 were successfully matched with artist information, while 69 remained unmatched. I kept the unmatched observations.

8. **Create the `artist_popularity_group` column.**

   To distinguish between more-popular and less-popular artists, I calculated the median artist popularity score across unique matched artists. I calculated the median using artists to prevent artists with multiple tracks from having a greater influence on the threshold for grouping.

   The median artist popularity score was 62. Artists with a popularity score below 62 were categorized as Less-Popular, while artists with a popularity score of 62 or higher were categorized as More-Popular.

   | Artist Popularity Group | Popularity Score | Number of Tracks |
   | --- | --- | ---: |
   | Less Popular | Below 62 | 1,052 |
   | More Popular | 62 or higher | 3,678 |
   | Unmatched | Missing | 69 |
   | Total | | 4,799 |

   This column allows comparison of the relationship between explicit content and track popularity across the two artist popularity groups, which directly addresses my research question.

### Result
  My cleaned DataFrame has 4,799 rows and 27 columns. Since the merged DataFrame contains a large number of columns, I filtered out to keep only data relevant to my research.

  This is the first five rows of my cleaned DataFrame. 

| track_name | primary_artist | track_genre | popularity | explicit | artist_popularity | artist_popularity_group |
| --- | --- | --- | ---: | --- | ---: | --- |
| Zara Zara | Bombay Jayashri | classical | 58 | False | 55.0 | Less Popular |
| Kajra Re | Shankar | classical | 59 | False | 45.0 | Less Popular |
| Zara Zara - Lofi | Bombay Jayashri | classical | 54 | False | 55.0 | Less Popular |
| Vaseegara | Bombay Jayashri | classical | 68 | False | 55.0 | Less Popular |
| Zara Zara - LoFi Chill | Bombay Jayashri | classical | 59 | False | 55.0 | Less Popular |

There are 1002 missing(null) values in the 'tempo' column and 69 missing values in each artist-related columns.

### Univariate Analysis

For my first univariate analysis, I examined the distribution of track popularity. There is a large concentration of tracks with popularity scores near zero. There is also another concentration of tracks with popularity scores between approximately 70. This graph shows that track popularity is not evenly distributed across the dataset. 

<iframe src="assets/track_popularity.html" width="100%" height="500" frameborder="0"></iframe>

For my second univariate analysis, I examined the distribution of artist popularity across track observations. The distribution is left-skewed, with a high concentration of tracks associated with artists whose popularity scores are around 75. The vertical line represents the median artist popularity score of 62.

Although I used the median to distinguish between more-popular and less-popular artists, the number of tracks associated with each group is not evenly distributed. This is because some artists are associated with multiple tracks in the dataset.

<iframe src="assets/artist_popularity.html" width="100%" height="500" frameborder="0"></iframe>

### Bivariate Analysis

### Interesting Aggregates

## Assessment of Missingness

### NMAR Analysis

### Missingness Dependency

## Hypothesis Testing

## Framing a Prediction Problem
