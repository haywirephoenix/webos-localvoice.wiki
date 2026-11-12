# Troubleshooting

**"Voice is blocked: this TV's microphone service is turned off"**
Something has stopped `voiceinput`, which supplies the remote's microphone, usually a privacy tool such as lifesgoodwithoutspying's **Voice** switch. Local Voice leaves that choice alone and resumes once `voiceinput` is back. With lifesgoodwithoutspying 0.12 or later, turn on both Local Voice exceptions in its **Exceptions** tab and choose **Apply changes**. See [[Installing]].

**"lifesgoodwithoutspying answers for voice: allow Local Voice in its Exceptions tab"**
lifesgoodwithoutspying's stand-in holds LG's voice service name. Turn on **Local Voice: voiceconductor** in its **Exceptions** tab, choose **Apply changes**, then turn Local Voice on again.

**"Open Local Voice to download a speech model"**
No model is on the TV, which is how Local Voice starts since 0.4.0. Download one in **Speech models**.

**"Voice is starting, try again in a moment"**
The model is still loading. That takes about 5 seconds for tiny and 12 for base, after Local Voice starts or you switch model.

**"Nothing heard"**
Your voice stayed below the speech level. Watch the meter on the app's page while you speak: it should turn green. Lower the speech level with **-**, or use **Set up microphone**.

**"Nothing recognised", or the wrong words**
The audio reached the recogniser, but it found no words or misheard them. Very short or very quiet phrases are hardest. Hold the button for the whole phrase and speak a little louder. With Moonshine base-en, try tiny-en.

**"The remote did not answer"**
The remote was asleep. Press any button to wake it and try again.

**Nothing happens when you press the microphone button**
With **Hold**, a quick press does nothing: hold it. Check that **Microphone button** is not set to **None**, and that Local Voice is turned on.

**Words are not typed into a text box**
The box must be selected, with the on-screen keyboard showing. If the orb appeared rather than a toast, the box was not detected.

**Words are not typed into Kodi**
Open Kodi's keyboard first. If the orb says to turn on remote control, in Kodi open **Settings > Services > Control** and turn on **Allow remote control from applications on this system**.

**Still stuck**
Turn on **Debug log**, try again, and include `/tmp/localvoice/log.txt` in an [issue](https://github.com/haywirephoenix/webos-localvoice/issues). It contains what you said, so read it first, and turn the debug log off afterwards to delete it.
