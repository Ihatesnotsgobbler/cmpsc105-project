Report highlighted
 · TXT
## Introduction
The music industry is increasingly shifting from intuition-based decisions to data-driven approaches in artist development and also music production. Our aim for this project was to investigate whether there really is a quantifiable formula for a hit song in the era of streaming music. This report explores that with an in-depth analysis of our three hypotheses.
 
Our main goal throughout this project was to identify patterns between musical characteristics and track popularity clearly. We created three hypotheses; firstly, examining whether shorter songs are more popular than standard tracks, secondly, whether the relationships between audio features and popularity differ across a multitude of genres. Through these analyses, we wanted to determine whether Spotify’s audio features could provide insightful information for making crucial musical and promotional decisions in the 21st-century music industry.
 
# Data Background and What We Did
Our original dataset contained 114,000 rows across 114 genres with 1000 track entries per genre. The raw dataset's unit of observation was a track-genre combination, meaning a single track could appear multiple times under different genres.
 
The dataset included Spotify-generated audio features such as danceability, energy, tempo, acousticness, valence, and loudness. These features are considered black box measurements because their calculation methods are not fully available to us. Popularity, measured on a scale from 0 to 100, was used as an indicator of track success rather than a direct measure of streaming counts.
 
During data cleaning, we removed an entire incomplete row and an unnecessary index column. We also identified <mark>24259 repeated track entries</mark>, and rather than simply deleting them and causing loss of valuable data, we grouped observations by track ID and averaged numerical features and popularity scores. We combined genre labels into sorted lists. Lastly, we mapped the <mark>114 original genres into 20 broader categories</mark> to make comparisons more manageable while preserving the original labels.
 
# Hypothesis, Methodology, and Results
Hypothesis 1: Songs under 2:30 are more popular than longer songs.
As the title reads, we initially hypothesised that shorter songs could achieve higher popularity scores because their shorter duration might encourage listeners to stream them repeatedly. In order to test this hypothesis, we divided the tracks into two groups based on duration and conducted a one-sided permutation test using about 2,000 randomly simulated shuffles. The null hypothesis stated that both these groups had equal average popularity.
 
 
<mark>Short (<2:30): n=12805, mean popularity=30.0689</mark>
<mark>Standard (>=2:30): n=76936, mean popularity=33.7193</mark>
<mark>The observed difference was -3.65 points, with a simulated one-sided p-value of 1.00.</mark> Short songs averaged 30.07 in popularity while standard-length songs averaged 33.72, meaning that <mark>shorter songs actually scored 3.65 points lower</mark>. When we ran 2,000 random shuffles, not a single simulation showed that short songs are outperforming standard-length ones, providing us with a p-value of 1. All 2,000 shuffled differences were at or above −3.65, and none came anywhere close to showing short songs ahead, so p = 1.0. From the perspective of a record label, these results show that <mark>shortening songs alone cannot increase popularity</mark> as it is not the sole reliable strategy. Many other factors are involved, such as the artist’s fame, quality, and popularity.
 
# Hypothesis 2: The relationships between valence, acousticness, and popularity differ across the genres.
<mark>We saw almost no overall correlation between valence, acousticness, and popularity.</mark> However, we hypothesised that these relationships could certainly differ depending on the genre as different audiences prefer different music or sounds. Therefore, we calculated the Pearson correlations and covariance across the entire dataset and compared them with those for single-genre hip-hop and metal tracks from our unique list. This helped avoid overlapping any genre memberships.
 
These results show that <mark>musical features may relate to popularity differently depending on the genre</mark>. However, these are correlations, not proof of cause and effect, and additional testing will give us more accurate results.
 
# Hypothesis 3: The top 5% of tracks have higher danceability, energy, and loudness with less variability.
We hypothesised that highly popular tracks would share more consistent audio characteristics despite the weak overall correlations observed earlier. We used the <mark>95th percentile popularity threshold of 67</mark> to identify hit tracks and compared them with the remaining tracks. We focused on the median, variance, and interquartile range (IQR) to examine both typical values and variability.
 
<mark>Hit tracks had higher medians and lower variability across all three features, descriptively supporting our hypothesis.</mark> However, <mark>the median differences were relatively small, particularly for energy, and the distributions overlapped considerably.</mark> This suggests that <mark>popular songs tend to have a more consistent audio character</mark>, but making these does not guarantee commercial success.
