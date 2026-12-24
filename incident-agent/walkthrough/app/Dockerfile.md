# `app/Dockerfile`

- **`COPY app app` and `COPY tools tools`**, and nothing else. The fault catalogue with the true causes is not in the image at all. That is stronger than "the code does not import it".
- **Requirements before the code**: Docker keeps finished steps. When only the code changes, the packages are not installed again.
- **`USER nobody`**: if someone breaks in, they are not root in the container.
- **`--host 0.0.0.0`**: listen to other containers too. The default, 127.0.0.1, is only the container itself.
