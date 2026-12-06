# UFC GOAT Debate

**Who is the greatest UFC fighter of all time? A data answer, plus a fight predictor.**

> The source code is private. This repository is a public overview of the project.

## What it does

1. **Scraper (Python)** collects every fight and fighter from ufcstats.com: reach, height, stance, career stats,
   and per-fight strikes by position, takedowns, control time and knockdowns. It runs slowly on purpose and can resume where it stopped.
2. **Elo rating system (C++)** replays the full UFC history fight by fight and rates every fighter,
   giving a ranking of the all-time greatest based on who they beat and when.
3. **Fight predictor (Python, machine learning)** predicts upcoming fights:
   - an ensemble of XGBoost, Random Forest, Gradient Boosting and Logistic Regression with calibrated probabilities
   - features from the stat differences between the two fighters (striking, wrestling, reach, age, streaks, ranking)
   - a fighting-style classifier (striker, wrestler, grappler, counter-striker...)
   - predicts the winner, the win probability and the likely method (KO/TKO, submission, decision)
   - fuzzy name search for fighters

## Tech

Python (pandas, scikit-learn, XGBoost, requests, BeautifulSoup) · C++ · CSV datasets with thousands of fights

Made by [Vlad Hamzu](https://github.com/vladhamzu).
