# Classifier Management

Select option 3 of the main menu to view a summary of performance metrics from all trained classifiers, change the active classifier, or delete a trained classifier. The classifier management menu looks like this:

```
wes@phishtest-4:~$ sudo docker-compose exec cli streamingphish                

   _____ __                            _
  / ___// /_________  ____ _____ ___  (_)
  \__ \/ __/ ___/ _ \/ __ `/ __ `__ \/ / __ \/ __ `/
 ___/ / /_/ /  /  __/ /_/ / / / / / / / / / / /_/ /
/____/\__/_/   \___/\__,_/_/ /_/ /_/_/_/ /_/\__, /
    ____  __    _      __                  /____/
   / __ \/ /_  (_)____/ /
  / /_/ / __ \/ / ___/ __ \
 / ____/ / / / (__  ) / / /
/_/   /_/ /_/_/____/_/ /_/         by Wes Connell
                                      @wesleyraptor


1. Deploy phishing classifier against certstream feed.
2. Operate phishing classifier in manual mode.
3. Manage classifiers (list active classifier and show available classifiers).
4. Train a new classifier.
5. Print configuration.
6. Exit.

Please make a selection [1-6]: 3
[+] Active classifier: better_training_data
[+] Other available classifiers:
        - wesley_v1
        - wesley_test_v2
        - who_dat
        - no_fqdn_keywords

1. Summarize accuracy metrics across all trained classifiers.
2. Show performance metrics from a single classifier.
3. Change the active classifier.
4. Delete a classifier.
5. Return to the main menu.
```

## Accuracy Metrics - All Trained Classifiers 

Select option 1 of the classifier management menu to see a summary of accuracy metrics for all trained classifiers. The purpose of training additional classifiers is to explore how changes to the independent variables affect classifier performance (i.e. adding new training data, expanding/reducing features, using different algorithms, using different algorithm parameters, etc). One of the perks from building the application with docker-compose is that the classifiers don't disappear even after you make code changes and rebuild the `cli` container, because the classifiers persist to the `db` container.

```
Please make a selection [1-5]: 1
[+] Summary of classifier accuracy metrics:

[--- Test Set Accuracy ---]
0.9964  wesley_v1
0.9948  no_fqdn_keywords
0.9944  better_training_data
0.9944  wesley_test_v2
0.9936  no_tlds_included

[--- AUC [50%] ---]
0.9964  wesley_v1
0.9948  no_fqdn_keywords
0.9944  better_training_data
0.9944  wesley_test_v2
0.9935  no_tlds_included

[--- Recall [50%] ---]
0.9952  wesley_v1
0.9936  no_fqdn_keywords
0.9928  better_training_data
0.9928  wesley_test_v2
0.9902  no_tlds_included

[--- Precision [50%] ---]
0.9976  wesley_v1
0.9968  better_training_data
0.9968  wesley_test_v2
0.9959  no_tlds_included
0.9952  no_fqdn_keywords

[--- Feature Vector Size ---]
467     wesley_v1
465     better_training_data
465     wesley_test_v2
465     no_fqdn_keywords
414     no_tlds_included

[--- Training Set Accuracy ---]
0.9992  better_training_data
0.9992  wesley_test_v2
0.9989  no_fqdn_keywords
0.9988  wesley_v1
0.9968  no_tlds_included
```

## Accuracy Metrics - Single Classifier

Select option 2 to view the performance metrics for a single trained classifier:

```
Please make a selection [1-5]: 2
Please enter the name of the classifier you want accuracy metrics from: sample_classifier
[+] Accuracy metrics for classifier sample_classifier:
{
    "accuracy": {
        "true_positive_rate": "0.9893",
        "precision": "0.9874",
        "confusion_matrix": [
            [
                1006,
                13
            ],
            [
                13,
                1016
            ]
        ],
        "recall": "0.9883",
        "false_positive_rate": "0.0128",
        "test_set_accuracy": "0.9873",
        "auc_score": "0.9873",
        "training_set_accuracy": "0.9958"
    },
    "info": {
        "algorithm": "LogisticRegression",
        "training_samples": {
            "phishing": 4170,
            "not_phishing": 4019
        },
        "training_date": "2018-04-24 22:50:10.094880",
        "feature_vector_size": 348,
        "parameters": {
            "dual": false,
            "fit_intercept": true,
            "n_jobs": 1,
            "class_weight": null,
            "max_iter": 100,
            "random_state": null,
            "warm_start": false,
            "solver": "liblinear",
            "verbose": 0,
            "intercept_scaling": 1,
            "tol": 0.0001,
            "C": 10,
            "penalty": "l2",
            "multi_class": "ovr"
        }
    }
}
```

## Changing the Active Classifier

Select option 3 to change the active classifier if more than one classifiers are available in the database:

```
Please make a selection [1-5]: 3
Please enter the name of the classifier you'd like to activate: newest_classifier
[+] Activated new classifier, newest_classifier, in configuration.
[+] Active classifier: newest_classifier
```

## Deleting a Classifier

Select option 4 to delete a trainer classifier:

```
Please make a selection [1-5]: 4
Please enter the name of the classifier you'd like to delete: newest_classifier
[+] Deleted classifier newest_classifier.
```