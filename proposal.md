# Deliverable 2: Data Exploration 
  1.
- Using the 95th percentile of popularity (67.0) on deduplicated tracks (4,520 Hits vs. 85,221 Standard), Hit tracks show a higher median and mean—and a smaller variance and IQR—than Standard tracks across energy (median 0.689 vs. 0.676, variance 0.0407 vs. 0.0671), danceability (median 0.625 vs. 0.573, variance 0.0238 vs. 0.0315), and loudness (median -6.1235 vs. -7.2550 dB, variance 13.2942 vs. 27.8617). While the narrower spread indicates a somewhat tighter "sweet spot" for hits—especially in avoiding very quiet or low-energy/low-danceability tracks—the distributions still overlap widely, showing a producer that these features are tendencies rather than a guaranteed hit formula.
2.
- Across the 89,741 unique tracks, popularity has essentially no linear relationship with valence (cov = -0.0624, corr = -0.0115) and a negligible negative correlation with acousticness (cov = -0.2705, corr = -0.0388). Higher valence (musical positivity) does not reliably track with higher popularity across the full dataset.
- Splitting into hip-hop (n = 842) and metal (n = 232) shows that correlations shift by genre: in hip-hop, valence remains near zero (cov = -0.1258, corr = -0.0176) while acousticness turns moderately positive (cov = 1.6659, corr = 0.2669), whereas metal shows a weak-to-moderate negative correlation for valence (cov = -0.7836, corr = -0.1886) and a slight negative correlation for acousticness (cov = -0.1249, corr = -0.0731). Because correlations are modest and change depending on the genre, label executives cannot apply a single universal "hit formula" across their entire catalog and must account for genre norms, artist reach, and promotion.
3. 
 - Testing whether songs under 2 minutes and 30 seconds have higher average popularity than standard-length songs uses the null hypothesis that short songs do not have a higher mean popularity than standard songs, and the alternative hypothesis that short songs have a higher mean popularity. In the 2,000-shuffle simulation, short songs (12,805 tracks, mean popularity 30.0689) actually averaged lower popularity than standard-length songs (76,936 tracks, mean popularity 33.7193), giving an observed difference of -3.6504 and a one-sided p-value of 1.0000. We fail to reject the null hypothesis, concluding that shorter tracks do not yield higher average popularity and the executive's assumption is not supported
# Project pitch: Data Exploration 
- ><u>Question 1 : Are shorter songs more popular than longer songs</mark></u>

<mark>Why it matters:</mark>
- Shorter songs might encourage listeners to replay the track more often and potentially increase the song's overall streams. Understanding whether song duration is associated with popularity could help record labels make informed decisions about song production and recommended track lengths.

<mark>How can we investigate it:</mark>

- We will use [ duration_ms ]  as our independent variable and [ popularity ] as our target variable. First, we will convert song duration from milliseconds into minutes for easier interpretation. We will group songs into three categories: short (under 3 minutes), medium (3–4 minutes), and long (over 4 minutes). We will then calculate and compare the average popularity scores of each group using a bar chart and box plot. We can also make a scatter plot to examine whether there is a correlation between song duration and popularity.
- ><u>Question 2 : Does explicit content influence a song's popularity?</mark></u>

<mark>Why it matters?</mark>

- Explicit content may influence a song's target audience, as some people feel more connected to songs with explicit language, while others find it improper. Record labels need to understand whether songs containing explicit lyrics perform differently from clean versions, as this could affect marketing strategies and decisions about releasing alternative versions of songs.

<mark>How can we investigate it?</mark>

- We will use [ explicit ] as our grouping variable and popularity as our target variable. We will divide the dataset into two groups: explicit songs (True) and non-explicit songs (False). We will calculate the average and median popularity scores for both groups and compare their distributions using side-by-side box plots. This will help us determine whether explicit content is associated with higher or lower popularity scores.
><u>Hypothesis 3 : Songs with high danceability and high energy lead to greater song popularity.</mark></u>

<mark>Why it matters?</mark>

- Identifying whether songs with both danceability and high energy tend to be more popular could help record labels recognise potentially successful musical styles and guide artist development.

<mark>How can we investigate it?</mark>

- We will use [ danceability ] and [ energy ] as our independent variables and [ popularity ] as our target variable. We can divide songs into four groups based on whether their danceability and energy scores are above or below 0.5, creating high-danceability/high-energy, high-danceability/low-energy, low-danceability/high-energy, and low-danceability/low-energy categories. We can calculate the average popularity score for each group and compare them using a bar chart. We can also use scatter plots to examine the relationship between these two audio characteristics and the song's popularity.