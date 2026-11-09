# For developers

## Using Local Voice from another app

Check for the app with `luna://com.webos.applicationManager/getAppInfo` (`{"id":"com.haywire.localvoice"}`), then call the usual method. Replies arrive in order, ending with `sessionEnd`:

```sh
luna-send -i luna://com.webos.service.voiceconductor/recognizeVoiceWithDetails '{"autoEndDetection":true,"subscribe":true}'
```

| `event` | Meaning |
|---|---|
| `registered`, `sttStart` | The request was accepted |
| `sttVoiceLevel` | `level`, 0 to 100, while listening |
| `sttResult` | `text`, an array holding the phrase; absent if nothing was recognised |
| `sttEnd`, `sessionEnd` | Finished |

`cancelRecognition` with the `voiceTicket` of a reply ends a phrase early.

For a live level meter, subscribe to `getVoiceUiEvents` (`{"subscribe":true}`). Each reply holds `mean`, the mean level of the last tenth of a second, and `speechLevel`, the level that counts as speech.

## Building

```sh
pip install ziglang
python tools/build.py
```

`tools/build.py` downloads the engine and libraries into `.cache`, checks each against a pinned SHA-256, compiles `native/lvengine.c` for 32-bit ARM, and writes `dist/com.haywire.localvoice_<version>_all.ipk`. It also writes the release manifest and `docs/apps.json`, the older Homebrew Channel repository. After a release, run `python tools/update.py` in [webos-homebrew](https://github.com/haywirephoenix/webos-homebrew) to update the main one. Their checksum is of that build, so publish the IPK from the same run. `--sources` copies the source of the bundled GPL and LGPL libraries to `dist/sources`, to attach to the release.

## Testing

```sh
node tests/detector.test.js
node tests/ctl.test.js
node tests/models.test.js
```

## Changing how the level looks

The constants at the top of `app/level.js` set how the bars and meter are drawn, without changing what is detected: `GAIN`, `FLOOR`, `TOP`, `CLEAR` and `LOUD`.

## Files on the TV

| Path | What |
|---|---|
| `/var/lib/webosbrew/localvoice.conf` | Whether Local Voice is turned on |
| `/var/lib/webosbrew/localvoice.speech` | The speech level |
| `/var/lib/webosbrew/localvoice.button` | The microphone button setting |
| `/var/lib/webosbrew/localvoice.model` | The chosen model |
| `/var/lib/webosbrew/localvoice.debug` | Present while the debug log is on |
| `/media/developer/localvoice/models` | Downloaded models |
| `/tmp/localvoice` | The running service's files and the debug log, root only |

`init/ctl.sh` in the app controls all of this, run as root through the Homebrew Channel's exec. Its comments list its commands.
