# `app/Dockerfile`

- **`COPY`** takes only the folders that the agent needs. The fault catalogue with the true causes is not in the image at all. That is stronger than "the code does not import it".
- **Requirements before the code**: Docker keeps finished steps. When only the code changes, the packages are not installed again.
- **`COPY rag/models.py` alone, then `RUN python -m rag.models`** (M4): the models are downloaded while the image is built, so the running service needs no internet. Docker repeats this step only when `rag/models.py` changes. *If we copied all of `rag/` first*, every small change to the search would download 220 MB again.
- **`USER nobody`**: if someone breaks in, they are not root in the container.
- **`--host 0.0.0.0`**: listen to other containers too. The default, 127.0.0.1, is only the container itself.
