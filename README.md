# TxtVibs-6-Class-Emotion-Detection
Classify social media comments into 6 emotions 

## Run the API with Docker

From the repository root, build and start the API:

```bash
docker compose up --build
```

The API is available at <http://localhost:8000>, with interactive documentation at
<http://localhost:8000/docs>. Stop the service with `docker compose down`.

The image includes the FastAPI backend and the trained artifacts in `app/pickles/`.
The notebooks are excluded from the Docker build.
