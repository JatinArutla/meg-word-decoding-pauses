# MEG word predictions reflect preceding pauses when words are decoded independently

Code and notebooks accompanying the paper of the same title, a follow-up study to the 2026 PNPL Competition. The study uses an MEG word decoder trained on LibriBrain100 that decodes each word independently. It examines how the decoder's predictions differ depending on whether a pause precedes the spoken word.

![Top-10 predictions for occurrences of "the" with and without a preceding pause](figures/example.png)

In the predictions for *the*, *but* appears in the top ten for 5% of the occurrences without a preceding pause and 65% of those after one, while *him* falls from 28% to 2%. In training, *but* often follows a pause and *him* rarely does.

Incorrect candidates that frequently followed pauses in training tend to receive higher relative scores after a pause, and a similar pattern is observed in 31 unseen listeners.

![Change in the score of each of the 50 candidate words after a pause, against how often the word follows a pause in training, for listener 0 and the unseen listeners (first training run)](figures/score_changes.png)

Retraining the decoder so that 39 of the 50 candidates follow pauses at the same rate in training weakens this relationship. Compared with retraining using the original frequencies, overall balanced top-10 accuracy falls by 1.7 percentage points.

## Reproducing the paper

The [score files used in the paper](https://www.kaggle.com/datasets/delhialli/pnpl-2026-scores) are available on Kaggle. With this dataset attached, notebooks 3 and 5 reproduce the results in Section 3 and Appendices B to D.

To reproduce the experiments from the original recordings, run notebook 1 on Kaggle and attach its output to notebooks 2 and 4. Notebooks 3 and 5 then use the score files produced by notebooks 2 and 4, respectively.

Notebooks 2 and 4 were run on a Tesla T4 GPU with PyTorch 2.11.0.

## Data and model

Only the public recordings are used, not the hidden competition test sets. The decoder and recording split follow the independent decoding approach of [Jayalath and Parker Jones (2026)](https://arxiv.org/abs/2609.40359).