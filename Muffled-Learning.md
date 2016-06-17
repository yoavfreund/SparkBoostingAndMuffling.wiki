# Muffled Learning

Muffled learning is a generic framework for semi-supervised learning, which uses unlabeled data to regularize learning by muffling the guidance provided by the labeled data. Please see paper list on the front page of this wiki for details.

We implement muffled learning by minimizing the convex "slack function" derived in the framework. This is done in ```slack_minimizer.py```, which itself contains further documentation.