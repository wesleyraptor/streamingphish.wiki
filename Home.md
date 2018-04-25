- [Setup and Install](https://github.com/wesleyraptor/streamingphish/wiki/Setup-and-Install)
- [Jupyter Notebook](https://github.com/wesleyraptor/streamingphish/wiki/Jupyter-Notebook)
- [CLI Utility](https://github.com/wesleyraptor/streamingphish/wiki/CLI-Utility)
  - [Training and Retraining Classifiers](https://github.com/wesleyraptor/streamingphish/wiki/Training-and-Retraining)
  - [Classifier Management](https://github.com/wesleyraptor/streamingphish/wiki/Classifier-Management)

## General Implementation Information

### Configuration

The configuration file at **cli/config/config.yaml** is used by the CLI tool and defines several criteria, such as:
- Certstream logging (include issuer CA, include root CA, include log source, etc)
- Active classifier
- Data sources for features and training data
- Classifier thresholds for phishing predictions

### Training Data

The **training_data/** folder is bind-mounted from the host system directly into the **cli** container. Any changes to the training data, features, keywords, targeted brands, or TLDs will persist to the host system in the **training_data/** folder regardless of the state of the underlying container.

The list of phishing domains used for training are in the **training_data/malicious/** folder. The list of benign domains used for training are in the **training_data/benign/** folder.

### Phishing Predictions from Certstream

Fully-qualified domain names (FQDNs) predicted as phishing will be written to a bind-mounted folder named **predictions/**. Log files will be generated in this folder based on the scoring thresholds defined in **cli/config/config.yaml**. The score produced by the classifier when evaluating a host will always be between 0 and 1 (1 == phishing, 0 == benign). FQDNs with higher scores are more likely to be phishing. The default thresholds are as follows:
  - "High" threshold is 0.90 and above
  - "Suspicious" threshold is between 0.90 and 0.75
  - "Low" threshold is between 0.75 and 0.60

  Any FQDN with a score of 0.60 or lower will not be logged.