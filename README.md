# County votes in 2016: a modeling exercise

> **Class project, shown as a demonstration.** I made this for CSCI 516 (Fundamentals of AI/ML) at William & Mary in fall 2026. The data and course materials aren't included, so the notebooks are for reading and won't run as they are. The analysis and writing are mine.

The project used demographics and 2012 election results for 2,856 US counties to answer two questions about 2016:

1. **[Which candidate carried each county?](vote16_classification.ipynb)** (classification)
2. **[How many votes did each candidate receive?](vote16_regression.ipynb)** (regression)

## What I tried

- **Classification:** a decision tree, a random forest and k-nearest neighbors, then two ways of handling the imbalance between the classes: SMOTE and class weights.
- **Regression:** ordinary least squares, ridge, LASSO and a regression tree for each candidate, with several scalers and transformations.

## Results

**Classification.** The final random forest got 96.5% of the held-out counties right: 89 of the 90 Clinton carried, and 463 of the 482 Trump carried. About 84% of all counties went to Trump, so always guessing Trump would score about 84%.

After the course, I compared it with simpler options, using 5-fold cross-validation on every county:

| Model | Accuracy | Clinton counties | Trump counties |
|---|---|---|---|
| Assume the 2012 winner repeats | 92.4% | 96.0% | 91.8% |
| Random forest | 95.7% | 98.2% | 95.2% |
| **Logistic regression, same columns** | **97.1%** | **98.0%** | **97.0%** |
| Random forest without 2012 votes | 90.2% | 89.1% | 90.4% |

**Regression.** Scores are R² on held-out counties, where 1 is perfect.

| Model | Clinton votes | Trump votes |
|---|---|---|
| Ordinary least squares | 0.9939 | 0.9820 |
| Ridge | 0.9938 | 0.9782 |
| LASSO | 0.9914 | 0.9756 |
| Regression tree | 0.9726 | 0.9631 |
| Baseline: 2012 Democratic votes used as the prediction | 0.9826 | not run |

## What I learned

- **Choosing the columns mattered more than choosing the model.** After careful selection, even a small decision tree did well.
- **A high R² misled me until I plotted the errors.** Using the 2012 votes with no model already scores 0.98, because large counties dominate the measure. The plots show the linear models missing badly on small counties, where the tree does best despite its lower R².
- **A simple baseline should come first.** Most of the classifier's accuracy comes from the 2012 result, and logistic regression beats the forest.

## How this was made

I did the course project, including the original code and notes, without AI.

After the course, I prepared this version with Claude, an AI assistant. It rewrote the code to use standard scikit-learn in place of the course's helper code, fixed typos in my notes, wrote this README, and added the "Looking back" comparison. The rewritten code gives the same scores as my original.

## License

The code and writing are [MIT licensed](LICENSE).
