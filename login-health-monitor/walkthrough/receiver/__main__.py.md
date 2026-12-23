# `receiver/__main__.py`

## What this file is for
Receives messages from Alertmanager and writes each alert to a file with its arrival time. **Hostel:** the logbook next to the phone.

## Block by block
- **Python's built-in web server** is enough: a few requests per hour, inside Docker's network. For a public service I would use a real web framework.
- **`to_records`**: one message can hold many alerts, and we want one line per alert. It is a separate function without any network code, so it is easy to test.
- **`arrived = datetime.now(UTC)` is the first line of `do_POST`.** This time ends the detection-time measurement in M6. *If it came after parsing and writing,* our own work would be added to the result.
- **`MAX_BODY`**: refuse huge messages instead of reading them into memory.
- **400 for a broken message**: Alertmanager does not repeat after a 4xx answer. Repeating a broken message would never help.
- **Save first, answer 200 second.** If saving fails, Alertmanager gets an error and sends again. *The other way round,* an alert could be lost while Alertmanager believes it was delivered.
- **`lock`**: each request runs in its own thread. Without the lock, two messages could mix their lines.
- **One JSON record per line** (JSON Lines): adding a record never rewrites the file, and tools can read it line by line.
- **`make_server`** builds the server with a given file and port. Tests use port 0, which means "any free port".

## Dockerfile detail
`mkdir /data && chown nobody /data`: a new volume takes the owner of the folder it covers. *If removed:* the folder belongs to root and the service, which runs as `nobody`, cannot write.
