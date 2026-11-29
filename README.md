# CSE4705_FinalProject

Goal: See how models perform in second division vs first division, using Bundesliga. Also see best model for each and how it compares. Not done in literature, plus lots of room for expansion and future research. 

DEMO: use best model to predict next matchday's games with confidence and probability (and model)

For models, softmax has general structure, search through to find features (BEAM) and model structure. Find feature importance 
BEST ACCURACIES: first league consistent with literature. (+10% majority baseline). Feature importance very different for both.
1. .5424
2. .465

Note, with draws removed, accuracy around .80

TODO:

- Data cleaning process (on doc) (ALL)
- Run BN and Softmax Regression and see best model for both. (ALL)
- Literature Review (Kyle can do)

VALIDATION INSTRUCTIONS (on softmax chron):

- Load DEMO data
- Split 80/20 s.t 20 on newest data.
- Run time series split (like k-fold but increases amount per training per fold) on the 80 to find best model, and run beam search on train to find best feature combo
- Run on train to get train accuracy.
- Run best model on test for accuracy.
- Play around with threshold adjustments see if it increases accuracy for both.
