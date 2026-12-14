# Catching Attacks in Industrial IoT Traffic

I looked at the data first and trained models second. This repository shows both halves. One notebook digs into the WUSTL IIoT 2021 dataset to see what is actually in it. The other trains an MLP and an XGBoost model on it and asks which one I should trust.

## The data

The dataset has 1,194,464 network flow records and 49 columns. Each record is normal traffic or one of four attacks, which are DoS, Reconn, CommInj and Backdoor. I did not include the data here. Get it from the official page at https://www.cse.wustl.edu/~jain/iiot2/index.html and check its license.

The dataset authors say six fields should not be used for training because they can give away attack specific information. I removed all six before doing anything else. They are StartTime, LastTime, SrcAddr, DstAddr, sIpId and dIpId.

## Notebook 1, getting to know the data

I wrote most of this notebook so it works on any dataset, with one cell that handles the WUSTL specific fields. That way I can reuse it on the next dataset.

A few things stood out.

Attacks are rare. Normal traffic is 92.7 percent of the records and attacks are 7.3 percent, about 12.7 normal records for every attack. Within the attacks, DoS dominates at 90 percent. Backdoor and CommInj together are under 0.6 percent, so any model has very little to learn from for those two.

Many features say the same thing twice. Load, SrcLoad, SrcRate and Rate all correlate at 0.99 or higher. TotPkts, TotBytes, TotAppByte and Loss turned out to be the sum of their source and destination parts in almost every record, between 99.94 and 99.96 percent.

Almost nothing is missing. Only 9 records had missing values, so I dropped them.

I also ran a random forest to rank features. DstJitter matters most for the binary question of attack or not. IdleTime matters most when the model has to name the attack type.

## Notebook 2, MLP against XGBoost

This is where most of my care went, because it is easy to fool yourself on imbalanced data.

I split the records 70, 15 and 15 percent into training, validation and test sets, keeping the class balance in each. Then I undersampled the normal traffic in the training set only, down to three normal records for every attack. The validation and test sets stay untouched, so they still look like real traffic, with 13,052 attacks among 179,169 test records.

I chose everything on the validation set. That includes the MLP settings, the decision threshold for each model, and the final winner. The test set only reported the result.

For the MLP I compared five configurations. The winner has two hidden layers of 128 neurons with tanh activation. XGBoost used 200 trees with a maximum depth of 6.

Both models did extremely well on the test set.

The MLP reached an F1 of 0.9997 with a false negative rate of 0.0003.

XGBoost reached an F1 of 0.9998 with a false negative rate of 0.0002.

XGBoost won on validation F1, 0.9999 against 0.9998. That gap is tiny, and I would call it a tie.

## Why I do not fully trust those numbers

Scores this close to perfect deserve suspicion. They tell you how the models do on this dataset with a random split. They do not tell you how the models would do on another network or on traffic recorded months later. If I extended this project, I would test on data from a different time or setup.

## Running it

Use Google Colab. Put wustl_iiot_2021.zip in a Drive folder named Lab1_Data for notebook 1. Put dataset.zip in a Drive folder named Lab3 for notebook 2. Each zip holds one CSV. Notebook 1 asks which columns are the labels, so type Traffic and Target. To run it locally, install the packages in requirements.txt and change the Drive paths.

## Layout

```
IIoT_Intrusion_Detection_ML
    notebooks
        01_wustl_iiot_exploratory_analysis.ipynb
        02_mlp_vs_xgboost_intrusion_detection.ipynb
    README.md
    requirements.txt
```

Built with Python, pandas, NumPy, Matplotlib, Seaborn, scikit learn and XGBoost.

Nadeen Ahmad N.A
