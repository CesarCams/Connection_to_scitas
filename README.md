# Twitter sentiment analysis · Training and inference

**EPFL · Machine learning** · [Full project and notebooks](https://github.com/CesarCams/DigitalNomadie2)

This repository contains training scripts and prediction files for the Twitter sentiment classifier listed on my CV. The task is to predict whether a tweet expresses positive or negative sentiment.

For a first read, start with the [project overview](https://github.com/CesarCams/DigitalNomadie2#where-to-start). This repository collects the individual training runs and submission files from the same coursework.

## Two ways to use a pretrained language model

- **Extract features.** [BERTweet embeddings](save_embed_BERTweet.py) turn tweets into vectors. The [MLP](mlp.py) and [logistic regression](logistic_regression.py) scripts illustrate classifier options.
- **Fine-tune the encoder.** Compare [MiniLM](fine_tuning_miniLM.py) and [Twitter RoBERTa](fine_tuning_twitter_roberta.py) to see how tokenization, training and prediction work for each model.

## Reproducing the experiments

These are research scripts with local paths. The fine-tuning scripts expect positive and negative training files under `twitter-datasets/`. Check dataset paths and checkpoint names before running [MiniLM inference](pred_miniLM.py) or [RoBERTa inference](pred_twitter_roberta.py). The submission CSVs contain predictions, not evaluation scores.
