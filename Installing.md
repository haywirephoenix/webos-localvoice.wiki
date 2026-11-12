# Installing

Local Voice needs a rooted TV with the [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel).

## Install

1. In Homebrew Channel, open **Settings**, choose **Add repository** and enter `https://haywirephoenix.github.io/webos-homebrew/apps.json`. It also lists [Tailscale](https://github.com/haywirephoenix/webos-tailscale). The older address, `https://haywirephoenix.github.io/webos-localvoice/apps.json`, still works.
2. Install **Local Voice** from the list of apps.
3. Open **Local Voice** and choose **Turn on**.
4. Choose **Speech models** and download one. Moonshine tiny-en is the better first choice. See [[Speech models]].

Or download the `.ipk` from [Releases](https://github.com/haywirephoenix/webos-localvoice/releases) and install it with `ares-install`.

## Update

Updates appear in Homebrew Channel. After updating, open Local Voice and turn it off and on again, so that the new version's service starts.

## Uninstall

1. In **Speech models**, delete each model. Models are kept in `/media/developer/localvoice`, outside the app, so uninstalling leaves them behind otherwise.
2. Choose **Turn off**, which gives LG's voice service back and removes the card app.
3. Uninstall Local Voice in Homebrew Channel.

## With lifesgoodwithoutspying

[lifesgoodwithoutspying](https://github.com/lewisdoesstuff/lifesgoodwithoutspying) stops LG's voice services, and its **Voice** switch also stops `voiceinput`, which supplies the remote's microphone. While `voiceinput` is stopped, Local Voice cannot hear anything. It says so on its page and when you press the microphone button, and resumes by itself once `voiceinput` is back.

Since lifesgoodwithoutspying 0.12, the two work together with **Voice** on. Local Voice asks for two exceptions, which appear in lifesgoodwithoutspying's **Exceptions** tab, both off until you turn them on:

- **Local Voice: voiceinput** keeps `voiceinput` running, so the microphone works, while LG's other voice services stay stopped.
- **Local Voice: voiceconductor** lets Local Voice answer for LG's voice service in place of lifesgoodwithoutspying's stand-in, while Local Voice is running.

Turn both on, choose **Apply changes** in lifesgoodwithoutspying, then turn Local Voice on. Until both are on, Local Voice says which one it is waiting for.

Local Voice never overrides that app. Turning Local Voice off leaves that app's stubs in place, and LG's service only returns if nothing else is hiding it. Turn Local Voice off before removing lifesgoodwithoutspying.
