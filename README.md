# FIFA World Cup 2026 Match Predictor 🏆⚽

A machine learning model that predicts World Cup 2026 match outcomes using historical international football data going back to 1872.

## About
Built using logistic regression to predict whether a match results in a home win, away win, or draw. Features are engineered from raw historical match data — no external APIs or player ratings used.

## Dataset
International football results from 1872 to 2026 — 49,000+ matches.
Source: https://github.com/martj42/international_results

## Features Used
- Team form — win rate in last 5 matches
- Head to head history — last 10 meetings between teams
- Average goals scored — last 5 matches

## Model
- Algorithm: Logistic Regression (scikit-learn)
- Training data: All international matches from 2010 onwards
- Accuracy on test set: ~48-52%

## Prediction Results

### Matchday 1 — June 13/14 ✅✅❌❌
| Match | Predicted | Actual | Correct |
|---|---|---|---|
| Canada vs Bosnia | Draw | 1-1 Draw | ✅ |
| USA vs Paraguay | USA Win | 4-1 USA | ✅ |
| Qatar vs Switzerland | Switzerland Win | 1-1 Draw | ❌ |
| Brazil vs Morocco | Morocco Win | 1-1 Draw | ❌ |
**Score: 2/4 = 50%**

### Matchday 2 — June 14 ✅❌❌✅✅
| Match | Predicted | Actual | Correct |
|---|---|---|---|
| Germany vs Curacao | Germany Win | 7-1 Germany | ✅ |
| Netherlands vs Japan | Draw | 2-2 Draw | ✅ |
| Cote d'Ivoire vs Ecuador | Ecuador Win | 1-0 Cote d'Ivoire | ❌ |
| Sweden vs Tunisia | Tunisia Win | 5-1 Sweden | ❌ |
| Spain vs Cape Verde | Draw | 0-0 Draw | ✅ |
**Score: 3/5 = 60%**

### Matchday 3 — June 16/17 ✅✅❌✅
| Match | Predicted | Actual | Correct |
|---|---|---|---|
| France vs Senegal | France Win | 3-1 France | ✅ |
| Iraq vs Norway | Norway Win | 4-1 Norway | ✅ |
| Argentina vs Algeria | Draw | 3-0 Argentina | ❌ |
| Austria vs Jordan | Austria Win | 3-1 Austria | ✅ |
**Score: 3/4 = 75%** 🔥

### Overall: 8/13 = 61.5% 🎯

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib

## How to Run
Open the notebook in Kaggle or Jupyter and run all cells sequentially. Feature engineering takes 5-10 minutes.

## Future Improvements
- Add FIFA rankings as a feature
- Filter out friendly matches
- Use Random Forest for better accuracy
- Add player level data
