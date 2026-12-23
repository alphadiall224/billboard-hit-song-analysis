# What Makes a Hit Song? Billboard Music Analysis (2010–2019)

## Project Overview

What makes a song popular? Can musical characteristics such as danceability, energy, tempo, and duration help explain the popularity of a song?

This project explores approximately 600 Billboard hit songs from 2010 to 2019 to identify musical trends, examine relationships between audio characteristics and popularity, and provide data-driven recommendations for aspiring musicians.

## Business Problem

An aspiring musician wants to better understand the characteristics of successful songs before producing and releasing new music.

The objective of this project is to translate historical music data into actionable insights that can support creative and production decisions.

## Research Questions

- Which musical characteristics are associated with higher popularity?
- How have musical characteristics evolved between 2010 and 2019?
- Which genres have the highest average popularity?
- What distinguishes higher-popularity songs from lower-popularity songs?

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- DataCamp
- Git and GitHub

## Dataset

The dataset contains approximately 600 Billboard hit songs between 2010 and 2019.

The main variables include:

| Variable | Description |
|---|---|
| title | Song title |
| artist | Artist name |
| top genre | Musical genre |
| year | Billboard year |
| bpm | Tempo in beats per minute |
| nrgy | Energy |
| dnce | Danceability |
| dB | Loudness |
| live | Liveness |
| val | Valence |
| dur | Duration in seconds |
| acous | Acousticness |
| spch | Speechiness |
| pop | Popularity score |

**Data Source:** DataCamp practice project dataset.

## Methodology

1. Exploratory data analysis
2. Descriptive statistics
3. Correlation analysis
4. Historical trend analysis
5. Genre-based analysis
6. Popularity segmentation
7. Data-driven recommendations

## Key Findings

### 1. Musical Characteristics and Popularity

Loudness and danceability demonstrated the strongest positive correlations with popularity, while song duration demonstrated the strongest negative correlation.

However, all correlations were weak, suggesting that no individual musical characteristic strongly explains song popularity.

### 2. Evolution of Popular Music

Between 2010 and 2019:

| Characteristic | 2010 | 2019 |
|---|---:|---:|
| Danceability | 64.53 | 69.71 |
| Energy | 77.90 | 64.74 |
| Tempo | 122.06 | 112.45 |
| Duration (seconds) | 229.80 | 200.65 |

Billboard hit songs generally became shorter, more danceable, slower, and less energetic over the decade.

### 3. Genre Performance

Among genres represented by at least 10 songs:

| Genre | Song Count | Average Popularity |
|---|---:|---:|
| Electropop | 13 | 77.46 |
| Pop | 60 | 74.83 |
| Canadian Pop | 34 | 72.24 |
| Boy Band | 15 | 69.67 |
| Dance Pop | 327 | 64.36 |

Electropop achieved the highest average popularity, while dance pop was the most frequently represented genre.

### 4. Popularity Segmentation

Songs were divided into low, medium, and high popularity groups.

| Characteristic | Low | Medium | High |
|---|---:|---:|---:|
| Danceability | 61.95 | 65.22 | 66.10 |
| Energy | 70.87 | 73.39 | 67.31 |
| Duration | 228.87 | 225.41 | 219.60 |
| Tempo | 117.49 | 121.09 | 117.17 |

Higher-popularity songs tended to be more danceable and shorter in duration.

## Recommendations

Based on the findings, aspiring musicians could consider:

- Prioritizing catchy and danceable rhythms.
- Experimenting with shorter song structures.
- Exploring pop and electropop production styles.
- Using moderate tempos as creative reference points.
- Focusing on balanced production rather than maximum loudness.

These recommendations should support creative decisions rather than serve as a guaranteed formula for success.

## Limitations

- The dataset only contains songs that appeared on the Billboard list.
- Correlation does not imply causation.
- Genre sample sizes are unequal.
- Marketing, artist reputation, and lyrical content are not included.
- The dataset ends in 2019 and may not reflect current music trends.

## Conclusion

This project identified several patterns associated with popularity among Billboard hit songs. Danceability and shorter song duration emerged as consistent characteristics across multiple analyses.

Although no single musical feature strongly explains popularity, the findings provide useful insights into historical music trends and potential production strategies.

## Future Improvements

- Expand the dataset to include more recent songs.
- Compare Billboard hits with non-hit songs.
- Analyze lyrical sentiment and themes.
- Investigate artist reputation and streaming performance.
- Explore machine learning models using a more representative dataset.

## Author

Alpha Diallo

Data Science | Computer Science | Data Analytics
