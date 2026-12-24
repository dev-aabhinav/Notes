# `simulator/keycloak.py`

Sends the three requests a person makes.

- **OAuth words:** the **access token** is a short-lived ticket. The **refresh token** gets a new one without the password. Logging out cancels the session.
- **`async def` and `await`**: `await` means "this takes time, let others run meanwhile". One Python process can then wait for hundreds of answers at once. The waiter does not stand at one table until the food is ready.
- **`self._http`** is passed in and not created here. In tests we pass one that never touches the network. This is **dependency injection**.
- **`_post`**: every request needs the client's ID and secret and the person's address, so that is written once.
- **`X-Forwarded-For`**: a load balancer adds this header to say who the real visitor is. The simulator does the same for each person.
