# What Makes Players Recommend an Indie Game?

**CSC366 Final Project, Farmingdale State College**

Team: Ahmaed Thomas, Xavier Smith-Martin, Danilo Sanchez, [fourth member]

This project uses Steam data to explore which game features are linked to players recommending, or not recommending, indie games. We collected game details and player reviews from Steam, cleaned the data, calculated summary statistics, and created graphs to show what we found.

## Research Questions

1. Are certain prices or genres linked to higher recommendation rates?
2. What topics come up most in negative reviews?
3. How does player sentiment change after a game's release?

## Repository Contents

| File | Description |
| --- | --- |
| `Indie_Steam_Data_Collection.ipynb` | Collects the game list, game details, player reviews, and owner estimates |
| `Steam_Project_Data_Cleaning.ipynb` | Cleans the raw data and handles missing values |
| `Steam_Project_Summary_Statistics.ipynb` | Summary statistics for the key variables |
| `Steam_Project_Data_Charts.ipynb` | Creates the graphs used in our report and poster |
| `Steam_Project_Statistical_Analysis.ipynb` | Statistical tests (Spearman, Mann-Whitney U, Kruskal-Wallis, chi-square) and the complaint-category analysis |
| `games_raw.csv` / `reviews_raw.csv` | Data as collected, before cleaning |
| `games_clean.csv` / `reviews_clean.csv` | Cleaned data used for analysis |

## Data Sources

No API key is needed for any of these.

- **Steam Search page** (scraped with BeautifulSoup): list of Indie-tagged games and their review scores
- **Steam Store API**: price, genres, and release date for each game
- **Steam Reviews API**: up to 100 of the most recent English reviews per game
- **SteamSpy API**: estimated number of owners for each game

We do not save reviewer usernames or Steam IDs.

## How We Chose Our Sample

- **Indie in two ways:** each game has the player-voted "Indie" tag on Steam *and* is listed as "Indie" in its developer's genres.
- **At least 50 English reviews**, so each game has enough reviews to study.
- **Stratified by rating:** Steam lists popular games first, so a plain sample would be almost all positively reviewed games. We split games into rating groups using Steam's cutoffs (under 40%, 40–69%, 70–79%, and 80%+ positive) and sampled from each group.

The final dataset has **121 games** and **11,845 reviews**.

## Data Cleaning

- Converted release dates to a date format
- Converted the owner range (for example, "20,000 .. 50,000") into a single average number
- Dropped games whose review totals failed to download
- Filled empty review text with "Unreviewed"
- Checked for duplicate rows

## Key Findings

- **72.3%** of reviews in our sample recommended the game.
- **Cheaper games were recommended more:** games priced $0.01–$9.99 averaged 78.6% positive, compared with 69.4% for games priced $20–$29.99.
- **The price difference is statistically significant:** games under $10 had a median of 77.5% positive vs. 67.6% for games at $20+ (Mann-Whitney U, p = 0.024).
- **Genre mattered less than price:** Casual games were rated highest among the larger genres (78.6%) and Early Access (69.0%) lowest, but no genre differed significantly after correcting for 11 tests.
- **Bugs and crashes were the top complaint:** mentioned in 19.0% of negative reviews vs. 7.0% of positive ones, and three times as often for poorly rated games. Price and refunds (16.0%) and boring or repetitive gameplay (13.5%) came next; game length was rarely mentioned (under 2%).
- **Review volume tracks popularity:** games with more reviews had more estimated owners (Spearman correlation of 0.78).
- **Negative reviews were longer and written sooner:** a median of 40 words after 3.4 hours of play, compared with 23 words after 7.5 hours for positive reviews.

## Limitations

- Each rating group was given equal weight on purpose, so our sample has more poorly reviewed games than Steam really does. The overall recommendation rate is not typical of Steam as a whole.
- Few indie games with 50+ reviews score below 40% positive, so only 2 games in our sample are rated Mostly Negative.
- We collected the 100 most recent reviews per game, so older games' launch-period reviews are not included.
- Only English reviews were collected.
- Complaint categories were found with keyword lists, so those percentages are estimates.

## How to Run

1. Open the notebooks in [Google Colab](https://colab.research.google.com/).
2. Run them in this order:
   1. `Indie_Steam_Data_Collection.ipynb` (about 25–30 minutes; saves the raw CSVs to Google Drive)
   2. `Steam_Project_Data_Cleaning.ipynb`
   3. `Steam_Project_Summary_Statistics.ipynb`
   4. `Steam_Project_Data_Charts.ipynb`
   5. `Steam_Project_Statistical_Analysis.ipynb`
3. To skip collecting the data, start at step 2 using the CSV files in this repository.

The libraries used are `requests`, `beautifulsoup4`, `pandas`, `numpy`, `matplotlib`, and `scipy`. All are already installed in Colab.

## References

Guzsvinecz, T. (2025). Topic modeling of positive and negative reviews of Soulslike video games. *Computers, 14*(8), 339. https://www.mdpi.com/2073-431X/14/8/339

Guzsvinecz, T., & Szűcs, J. (2023). Length and sentiment analysis of reviews about top-level video game genres on the Steam platform. *Computers in Human Behavior, 149*, 107955. https://www.sciencedirect.com/science/article/pii/S0747563223003060

Jiang, Z. (2021). *Predicting the popularity of independent video games on the Steam platform* [Master's paper, University of North Carolina at Chapel Hill]. https://cdr.lib.unc.edu/concern/masters_papers/s1784v376

Rizani, M. N., et al. (2023). Application of meta-gaming concept to the publishing platform: Analysis of the Steam games platform. *Information, 14*(2), 110. https://doi.org/10.3390/info14020110

Tong, X., Willcock, I., & Sun, Y. (2025). Unraveling player's insights: A comparative analysis of topic modeling techniques on game reviews and video game developers' perspectives. *IEEE Transactions on Games, 17*(1), 167–180. https://ieeexplore.ieee.org/abstract/document/10552436

Viggiato, M., Lin, D., Hindle, A., & Bezemer, C.-P. (2022). What causes wrong sentiment classifications of game reviews? *IEEE Transactions on Games, 14*(3), 350–363. https://ieeexplore.ieee.org/abstract/document/9400710

Zukowski, C. (2023, July 18). *Was 2022 a bad year for indies?* How To Market A Game. https://howtomarketagame.com/2023/07/18/was-2022-a-bad-year-for-indies/
