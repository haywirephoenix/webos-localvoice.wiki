# Speech models

Local Voice comes with no speech model. Choose **Speech models** on its page to download one. Each model shows its real name, download size, disk space, memory use, speed and the address it comes from.

| Model | Download | On disk | Memory | Speed on an LG BX |
|---|---|---|---|---|
| Parakeet TDT 110M (quantized) | 108 MB | 131 MB | about 190 MB | about 0.9 s per second of speech |
| Moonshine tiny-en (quantized) | 30 MB | 44 MB | about 120 MB | about 0.5 s per second of speech |
| Moonshine base-en (quantized) | 111 MB | 141 MB | about 320 MB | about 0.9 s per second of speech |

**Parakeet is the best first choice.** In testing on the remote's microphone it got every phrase right, and it never repeats words. It takes about 14 s to load, and about 1 s longer than Moonshine tiny-en to recognise a phrase.

**Moonshine tiny-en** is the smallest and fastest. It sometimes repeats a short word ("settings settings"); Local Voice removes most of these repeats. **Moonshine base-en** is larger and slower, repeats short words too, and in testing it often returned nothing for a quiet voice.

Parakeet is by NVIDIA, under the CC BY 4.0 licence. Moonshine is under the MIT licence.

## Downloading

- A download shows its progress, size and speed, and can be cancelled.
- The free disk space is shown at the top. A download that will not fit, with room to unpack it and 50 MB to spare, is refused before it starts.
- A failed download says why, such as a missing file, no connection or a stalled transfer, and leaves nothing behind.
- Each download is checked against a pinned SHA-256 checksum, and thrown away if it does not match.
- The first model downloaded is used straight away.

## Switching and deleting

**Use** switches to a downloaded model, which takes a few seconds to load. **Delete** removes one. Deleting the model in use switches to another downloaded model, if there is one.

If the model in use keeps failing to start, for example because the TV is short of memory, another downloaded model takes over so that voice still works.

## Where models are kept

In `/media/developer/localvoice/models`, outside the app, so they survive updates. Delete them before uninstalling.

## Why the list is fixed

Only the models in Local Voice's own list, `app/models.json`, can be downloaded. You cannot add your own address. The recogniser runs as root and reads these files, so a file from anywhere else could run anything on the TV. It also only understands the kinds of model in the list: Moonshine and Parakeet. New models are added to the list in new releases.
