# `app/notify.py`

Pages the team on call: a short message with the most likely cause, its evidence, the recommended action and a link.

**Two kinds of errors**
- **`ChatUnavailable`**: no answer, too busy (429), or an error on their side (5xx). Trying again can help.
- **`ChatRefused`**: wrong token or unknown chat. It will be just as wrong in a second, so we do not try again.

**`post`** sends the message for both kinds of chat.
- **`from None`** cuts the connection to the original error. Telegram wants the token *in the address*, and some errors of `httpx` contain the address. *Without this*, the token could end up in a log, and whoever reads it controls the bot.
- For the same reason, we do not use the usual `raise_for_status()`: its message contains the address.

**`Notifier(Protocol)`**: the same idea as for the LLM. The agent knows only `send`. So a third chat means one more class.

**`TelegramNotifier`**
- It lowers the log level of `httpx`, which can log every address it calls.
- **No `parse_mode`**: Telegram could format the text. Then a star or an underscore in a log line could break the message, and an attacker could hide an address behind a harmless word.

**`harmless`**: chat apps turn `evil.example` and `@name` into links by themselves. Somebody who tries to log in with an address as the user name could get a clickable link into *our* message. `evil[.]example` cannot be clicked. Security people call this **defanging**. Numbers such as 51.144 stay as they are.

**`write_message`**: the link is added after the text was cut to the maximum. *If it were cut together with the text*, a long message would lose the one thing you need most.
