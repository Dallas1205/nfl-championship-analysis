# Offense Wins Games, Defense Wins Championships?

This Python and Jupyter project tests whether offense or defense better predicts regular-season wins and championships. It covers the NFL, NBA, NHL, and FBS college football for the 2005–2024 seasons, labeled by their starting year.

**[View the notebook and its saved results](Project%202.ipynb)**

## Key findings

- **Regular-season wins.** On the held-out 2020–2024 seasons, offense alone slightly outperformed defense alone. The model using both reached **62.5% accuracy** and **0.652 log loss**, compared with **54.7% accuracy** and **0.690 log loss** for the baseline.
- **Playoff performance.** In the rounds before the final, champions' defense ratings averaged **0.088 standard deviations below** their offense ratings. The 95% confidence interval ran from **−0.369 to +0.194** (*p* = **0.522**), so the data offer little evidence of an overall gap.
- **Championship prediction.** Using both regular-season ratings gave the best result. On the 2020–2024 test seasons, average negative log probability assigned to the eventual champion fell from **3.800** for the equal-chance baseline to **2.492** for the selected model. Lower is better.

## How the analysis works

Offense is measured by points or goals scored per game. Defense is measured by points or goals allowed per game. Team ratings are standardized within each sport and season for the comparisons across sports.

Game predictions use only scores available before each matchup. Championship models use regular-season ratings, with training on 2005–2014, model selection on 2015–2019, and testing on 2020–2024. The notebook also compares scoring in the championship round. Final scores leave out factors such as pace and opponent strength, so these results describe associations.

## Data and setup

The notebook embeds the data archive, including source notes. Game scores come from nflverse, Brandon Rollins's NBA archive and official box scores, NHL game summaries and brackets, and ESPN college football scores via SportsDataverse.

GitHub displays the saved notebook outputs. To rerun the analysis locally, download `Project 2.ipynb`, open a terminal in the folder containing it, and run:

```bash
python -m pip install jupyterlab pandas numpy matplotlib scipy scikit-learn
python -m jupyterlab
```

Open `Project 2.ipynb` in JupyterLab and choose **Run All Cells**.
