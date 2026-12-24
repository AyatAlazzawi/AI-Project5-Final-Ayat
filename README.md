# Predicting term deposit subscriptions

Ayat Al-Azzawi · INFO40975 · Project 5

[Open the notebook](AyatAlAzzawiFinalProject5.ipynb)

## Abstract

For my project, I used the UCI Bank Marketing dataset to predict whether a client subscribed to a term deposit. I removed 12 duplicate rows and used all 20 inputs from the remaining 41,176 records. I compared logistic regression, a decision tree and a random forest in PyCaret. I used F1 to compare them because only 11.27% of the clients subscribed. Random forest had the highest F1, so I tested six combinations of settings for it. On the 8,236 test records, it had 91.62% accuracy, 65.58% precision, 53.99% recall, an F1 score of 0.5922 and a ROC AUC of 0.9458. Even with that accuracy, it missed almost half of the actual subscribers. I would also test it without call duration before using it to decide who to contact, since the bank only knows how long the call lasted after it ends.

## Video presentation

[Watch my Project 5 presentation on Loom](https://www.loom.com/share/b3c69e45851e4ca88823d13fa3d6f93d)

## Reading the test results

The notebook displays the first five predictions from the 8,236 test records. Recall of 53.99% means the model found about 54 of every 100 actual subscribers. Precision of 65.58% means about 66 of every 100 clients the model predicted would subscribe actually did.

## Model comparison

I used the same training split and five-fold cross-validation for each model.

| Model | Mean F1 | Precision | Recall |
| --- | ---: | ---: | ---: |
| Random forest | 0.5760 | 0.6602 | 0.5112 |
| Decision tree | 0.5229 | 0.5082 | 0.5387 |
| Logistic regression | 0.5071 | 0.6654 | 0.4099 |

The decision tree found slightly more subscribers during cross-validation but made more false positive predictions. Random forest had the highest F1. The best settings in my six trials gave essentially the same validation F1 as the original forest.

## Running the notebook

1. Open `AyatAlAzzawiFinalProject5.ipynb` in Google Colab.
2. Run the first code cell to install PyCaret 4.0.0a8. If Colab asks for a restart, restart the session and continue from the import cell.
3. Run sections 1 through 7 in order. Section 1 downloads the data from UCI. Section 6 saves and reloads `artifacts/bank_classifier.pkl` in the runtime. The random seed is 42. Results can vary across library versions.

## Data and attribution

I used `bank-additional-full.csv` from the [UCI Bank Marketing dataset](https://doi.org/10.24432/C5K306) by S. Moro, P. Cortez and P. Rita. The data and sample rows are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I removed duplicate records and encoded the target.

Moro, S., Cortez, P. and Rita, P. (2014). [A data-driven approach to predict the success of bank telemarketing](https://doi.org/10.1016/j.dss.2014.03.001). *Decision Support Systems*, 62, 22–31.

My original work is available under the [MIT License](LICENSE). I adapted the [PyCaret example](https://github.com/pycaret/pycaret/blob/main/notebooks/01_classification.ipynb) for this assignment. The example is © 2026 Moez Ali and PyCaret contributors and retains its [upstream license](https://github.com/pycaret/pycaret/blob/main/LICENSE).
