Studying Spotify Streams: Exploring Explicit Content and Artist Popularity on Spotify

**Authors: Mia Jin**

## Overview
This data science project, conducted at UC San Diego for DSC 80, focuses on exploring the relationship between explicit content and track popularity, and whether this relationship differs between more-popular and less-popular artists on Spotify.

## Introduction
Music has become an integral part of many people's everyday lives. According to [ifpi.org](https://www.ifpi.org/ifpis-global-study-finds-were-listening-to-more-music-in-more-ways-than-ever/), an average individual spend 20.7 hours listening to music weekly. As someone who frequently listens to music on Spotify, I have always found it interesting to see which songs and artists become popular, especially with the annual release of Spotify Wrapped. This sparked my curiosity about what characteristics may contribute to a track's popularity. I wanted to investigate whether explicit content has a different association with track popularity depending on how popular an artist is.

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

### Cleaning
To make my analysis of the datasets more efficient and to ensure that the data was appropriate for answering my research question, I conducted the following data cleaning steps.

1. **Filter the music tracks dataset to include five selected genres.**

   I filtered the tracks dataset to only include specific genre: pop, hip-hop, rock, classical, and electronic. After filtering, I was left with 5,000 observations.

2. **Remove duplicate track IDs.**

   There were duplicate track IDs because they were recorded under multiple genres. I removed 201 duplicate observations and retained the first occurrence of each track ID to prevent the same track from being counted multiple times. Tracks associated with multiple genres are only going to be represented by one genre.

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

There are 1002 missing(null) values in the `tempo` column and 69 missing values in each artist-related columns.

### Univariate Analysis

For this analysis, I examined the distribution of track popularity. As the plot shows, there is a large concentration of tracks with popularity scores near zero. There is also another concentration of tracks with popularity scores around 70. This graph shows that track popularity is not evenly distributed across the dataset. 

<iframe src="assets/track_popularity.html" width="100%" height="500" frameborder="0"></iframe>

I also examined the distribution of artist popularity across track observations. The distribution is left-skewed, with a high concentration of tracks associated with artists whose popularity scores are around 75. The vertical line represents the median artist popularity score of 62.

<iframe src="assets/artist_popularity.html" width="100%" height="500" frameborder="0"></iframe>

### Bivariate Analysis

For my bivariate analysis, I examined the distribution of track popularity between explicit and non-explicit tracks. The box-plot shows that non-explicit tracks have a considerably higher median popularity score of 32 compared to the median popularity score of 7.5 for explicit tracks. However, both groups have a wide range of popularity scores.

<iframe src="assets/explicit_popularity.html" width="100%" height="500" frameborder="0"></iframe>

### Interesting Aggregates


For this section, I investigated the relationship between explicit content and track popularity across the two artist popularity groups. I used the table to calculate the average track popularity of explicit and non-explicit tracks for both more-popular and less-popular artists. Additionally, I calculated the difference between the average popularity scores of explicit and non-explicit tracks within each group.

| Artist Popularity Group | Non-Explicit | Explicit | Difference (Explicit - Non-Explicit) |
| --- | ---: | ---: | ---: |
| Less Popular | 43.05 | 51.95 | 8.91 |
| More Popular | 28.07 | 29.22 | 1.16 |

I learned that explicit tracks have an average popularity score approximately 8.91 points higher than non-explicit tracks for less-popular artists, while explicit tracks have an average popularity score approximately 1.16 points higher than non-explicit tracks for more-popular artists.

## Assessment of Missingness
After cleaning and merging the two datasets, I identified six columns containing missing values.
| Column | Missing Values | 
| --- | ---: | 
| tempo | 1002 |
| artist_id | 69 |
| artist_popularity | 69 |
| artist_followers | 69 |
| artist_genres | 69 |
| artist_popularity_group | 69 |

### NMAR Analysis
I believe that the missingness of the `tempo` column is NMAR because there are tracks that have inconsistent tempos and rhythms. The inconsistency could make it impossible for Spotify to analyze. Some songs switch up the tempo multiple times during the song, and Spotify couldn't identify the tempo value. The missingness of the artist-related columns could b NMAR as well as less-popular artists may not have enough data to fill out the dataset. 

### Missingness Dependency
To test missingness dependency, I focused on the missingness of `tempo` and `artist_popularity` in my data. All 5 artist-related columns have equal missingness pattern, I used `artist_popularity` to represent the missingness of columns.

### Tempo and Track Genre
**Null Hypothesis:** The distribution of track genres is the same for tracks with missing and non-missing tempo values


**Alternative Hypothesis:** The distribution of track genres is different for tracks with missing and non-missing tempo values

**Test Statistic:** Total Variation Distance (TVD) between the distributions of the track genre. 

**Significance Level:** 0.05

<iframe src="assets/genre_missingness.html" width="100%" height="500" frameborder="0"></iframe>

I performed 1,000 permutations by shuffling the missingness of `tempo` and calculated the TVD to generate an empirical distribution of the test statistic under the null hypothesis.

The observed TVD was 0.1541, and the resulting p-value was 0.0010. Since the p-value is less than my significance level of 0.05, I reject the null hypothesis. There is sufficient evidence to suggest that the missingness of `tempo` depends on `track_genre`.

### Tempo and Track Popularity
**Null Hypothesis:** The distribution of track popularity is the same for tracks with missing and non-missing tempo values.


**Alternative Hypothesis:** The distribution of track popularity is different for tracks with missing and non-missing tempo values

**Test Statistic:** The absolute difference in mean track popularity between tracks with missing and non-missing tempo values.

**Significance Level:** 0.05

I performed 1,000 permutations by shuffling the missingness of `tempo` and calculating the absolute difference in mean track popularity for each permutation.

The observed test statistic was 4.2633, and the resulting p-value was 0.0020. Since the p-value is less than my significance level of 0.05, I reject the null hypothesis. There is sufficient evidence to suggest that the missingness of `tempo` depends on `popularity`.

### Tempo and Musical Mode

**Null Hypothesis:** The distribution of musical mode is the same for tracks with missing and non-missing tempo values.

**Alternative Hypothesis:** The distribution of musical mode is different for tracks with missing and non-missing tempo values.

**Test Statistic:** Total Variation Distance (TVD) between the two distributions of musical mode.

**Significance Level:** 0.05

I performed 1,000 permutations by shuffling the missingness of `tempo` and calculating the TVD between the two distributions for each permutation.

The observed TVD was 0.0179, and the resulting p-value was 0.2977. Since the p-value is greater than my significance level of 0.05, I fail to reject the null hypothesis. There is insufficient evidence to suggest that the missingness of `tempo` depends on `mode`.

#### Missingness of Artist-Related Columns

I conducted two additional permutation tests to determine whether the missingness of `artist_popularity` depends on track genre and track popularity. I used the same permutation procedures and significance level of 0.05 as my previous tests.

| Tested Column | Test Statistic | Observed Statistic | P-value |
| --- | --- | ---: | ---: |
| Track Genre | TVD | 0.3361 | 0.0010 |
| Track Popularity | Absolute Difference in Means | 16.7718 | 0.0010 |

Both p-values are less than 0.05, therefore I reject the null hypothesis of independence for both tests. There is sufficient evidence to suggest that the missingness of the artist-related columns depends on track genre and track popularity.

### Conclusion of Missingness Analysis

Based on my permutation test results, I believe that MAR is a plausible missingness mechanism for `tempo` and the artist-related columns because their missingness was found to depend on other observed variables in the dataset.

## Hypothesis Testing

For my exploratory data analysis, I learned that explicit tracks do have a higher average popularity score than non-explicit tracks within both artist popularity groups. But, the difference in average track popularity is greater for less-popular artists. 

**Null Hypothesis:** The difference in average track popularity between explicit and non-explicit track is same for more-popular and less-popular artists

**Alternative Hypothesis:** The difference in average track popularity between explicit and non-explicit track is different for more-popular and less-popular artists

**Test Statistic:** The absolute difference between explicit and non-explicit mean track popularity gaps of two artist popularity groups

**Significance Level:** 0.05

I chose the absolute difference because I want to measure the magnitude of difference regardless of which group has larger popularity gap. 

I fitted a linear regression model that accounted for explicit content and artist popularity group seperately without including an interaction between the two variables. I performed a permutation test 1000 times in order to generate an empirical distribution of the test statistic under the null hypothesis. The observed test statistic was 7.7529.

The p-value I got was 0.0579, so with a standard significance level of 0.05, I fail to reject the null hypothesis as the results are not statistically significant. I cannot conclude that the difference in average track popularity between explicit and non-explicit tracks depends on the artist's popularity group. 

<iframe src="assets/hypothesis_testing.html" width="100%" height="500" frameborder="0"></iframe>

## Framing a Prediction Problem
I plan to predict the popularity of a track on Spotify, which is a regression problem as track popularity is a numerical value. 

I chose popularity as my response variable because through exploratory analysis, I got to learn about the differences track popularity based on track characteristic, so I thought I would be able to predict the popularity through musical characteristics. 

For evaluation, I will use the Root Mean Squared Error(RMSE). I chose RMSE over Mean Absolute Error because track popularity has a wide range and I want to minimize large inconsistency between predicted and actual scores. 

My time of prediction will be before a track is released, after the track has been recorded. The information we have prior making prediction are all the track data. I wouldn't have access to artist popularity or follower data. 

## Baseline Model
For my baseline model, I utilized a Linear Regression model and split my data into 75% training and 25% testing set. I selected explicit(Nominal) and energy(Quantitative) as my features. Explicit indicates if a track contains explicit content. Energy is the intensity of a track on a scale of 0 to 1. 

My baseline model has 1 nominal feature, 1 quantitative feature, and 0 ordinal features. 

I used OneHotEncoder to encode the Boolean values in explicit into numerical values. The training set had a RMSE of 29.76 and testing set had a RMSE of 30.95. 

I do not consider my baseline model to be good because considering that the popularity ranges from 0 to 100, 30.95 is almost at one third of popularity range. The reason for this could be that only explicit content and energy cannot capture the full variety of characteristics that impact track's popularity. With more data, the model can predict better.

## Final Model

For the final model I incorporated these features: explicit, energy, num_artists, and upbeat_score. 

num_artists represents the number of artists that contributed to that track. I separated individual artist names in the artists column and counted the number of artists listed for each track. I chose this feature because collaborations between artists may allow the track to be exposed to larger audience with greater fan base. 

upbeat_score was created by multiplying danceability by valence to identify tracks that are both danceable and positive. Positive songs could be appealing to play in social settings, increasing exposure and number of plays. 

For the final model, I used a Random Forest Regressor. As the relationship between a track's musical characteristics and popularity may not always be linear, a random forest regressor will allow the model to capture more complex relationships. 

I conducted GridSearchCV with 5 fold cross validation to tune the hyperparameters of max_depth and n_estimators of the RandomForestRegressor. The best combination of hyperparameters is 15 for max_depth and 200 for n_estimators. For max_depth, I tested values of 5, 10, 15, and None. For n_estimators, I tested 50, 100, and 200. The best combination of hyperparameters resulted in a cross-validation RMSE of 25.96. 

My final model had a testing RMSE of 26.87 compared to the baseline model RMSE of 30.95. 

## Fairness Analysis

My fairness analysis is more-popular vs. less-popular artists. I decided on these groups as it was an inspiration from my original research question.  I separated the artists into 2 groups using median(62) as it's threshold. 

X(less-popular artists): artists with popularity score below 62

Y(more-popular artists): artists with popularity score of 62 or higher

My evaluation metric is RMSE. 

**Null Hypothesis:** My model is fair. The RMSE for tracks for more and less popular artists is roughly the same, and any differences are due to random chance.

**Alternative Hypothesis:** My model is unfair. It's RMSE for tracks for more and less popular artists is different. 

**Test Statistic:** The absolute difference in RMSE between more and less popular artist groups.

**Significance Level:** 0.05
I calculated an RMSE of 23.14 for less popular artists and 27.80 for more-popular artists. The observed test statistic was 4.6585. I performed 1000 permutations to generate an empirical distribution of the test statistic under the null. 

The P-value was 0.002. Since the p-value is less than 0.05, we reject the null hypothesis that our model is fair. There is statistical evidence that the model performs differently between more-popular and less-popular groups. The model shows that it produces larger prediction errors for tracks by more-popular artists.

<iframe src="assets/fairness_analysis.html" width="100%" height="500" frameborder="0"></iframe>
