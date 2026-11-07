# Privacy and logging

## What stays on the TV

- Audio stays in memory and is dropped after each phrase. It is never saved or sent anywhere.
- Recognition runs on the TV. Local Voice only goes online to download a speech model you chose, from the address shown in **Speech models**.
- The words you said are kept for 30 seconds in a file only root can read, so that the card and the app's page can show them, and then deleted. They are never put in launch parameters, which the TV writes to its system log.

## Logging

Nothing about what you say or do is logged by default.

Problems are always logged, such as the recogniser failing to start or the microphone being unavailable. Those entries never include your words, voice levels or which app was open.

## The debug log

**Debug log** under **Troubleshooting** on the app's page turns on full logging, for tracking down a problem. Leave it off otherwise.

While it is on, each phrase is logged to `/tmp/localvoice/log.txt`, with:

- what you said
- which app it went to, or which app was open
- its voice levels and timings
- each press of the microphone button

The log is kept in memory, so it is gone when the TV restarts. Turning the debug log off deletes it straight away. Only root can read it.

Versions before 0.4.1 always logged each phrase's timing, levels and which app was open, in a log other programs on the TV could read. Update, then turn Local Voice off and on again to apply the stricter permissions.
