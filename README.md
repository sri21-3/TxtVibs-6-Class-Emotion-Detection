# TxtVibs-6-Class-Emotion-Detection
Classify social media comments into 6 emotions 

Docker Image is available in dockerHub you access it using below command

## Overview

Multi-label NLP inference container that classifies social media comments into 6 emotion categories: **Anger**, **Fear**, **Joy**, **Neutral**, **Sadness**, and **Surprise**.

Trained on the **GoEmotions** dataset (27 emotion labels plus `neutral`, 28 labels total), the fine-grained labels are mapped into these 6 broader categories during training to simplify prediction and improve label balance. For each input comment, the API scores all 6 classes and returns the **top 1–2 emotions** along with confidence percentages (using a `45%` threshold).

---

## Quick Start

Run the container locally on port `8000`:

```bash
docker pull srivatsava1/txtvibs-6-class-emotion-detection-api:slim
docker run -d -p 8000:8000 srivatsava1/txtvibs-6-class-emotion-detection-api:slim
```


## to run locally
## Run the API with Docker

Download pickle files using following links:
txtvibs/pickles/emotion_map.json - https://pub-1a290d9f51cd48e08ee49387426c5cb1.r2.dev/pickles/emotion_map.json

txtvibs/pickles/emotion_mlb.pkl - https://pub-1a290d9f51cd48e08ee49387426c5cb1.r2.dev/pickles/emotion_mlb.pkl

txtvibs/pickles/mlp_emotion_model.keras - https://pub-1a290d9f51cd48e08ee49387426c5cb1.r2.dev/pickles/mlp_emotion_model.keras

txtvibs/pickles/mlp_threshold.pkl - https://pub-1a290d9f51cd48e08ee49387426c5cb1.r2.dev/pickles/mlp_threshold.pkl

txtvibs/pickles/tfidf_vectorizer.pkl - https://pub-1a290d9f51cd48e08ee49387426c5cb1.r2.dev/pickles/tfidf_vectorizer.pkl

create a folder inside /app as pickles in the pickles folder add the pickle files downloaded

From the repository root, build and start the API:

```bash
docker compose up --build
```

The API is available at <http://localhost:8000>, with interactive documentation at
<http://localhost:8000/docs>. Stop the service with `docker compose down`.


The image includes the FastAPI backend.
The notebooks are excluded from the Docker build.
