# How it works

Web apps ask the TV's browser engine for speech recognition, and the engine calls LG's `com.webos.service.voiceconductor`. The remote's microphone button goes to the same service. Local Voice stands in for it:

1. A request, or a press of the remote's button, arrives.
2. The service opens the remote's microphone through LG's own `voiceinput`, and reads 16 kHz audio a tenth of a second at a time.
3. It compares how loud each tenth is with the speech level, to tell speech from quiet. A held press listens until it is let go. Otherwise listening stops after 1.2 s of quiet, after 7 s with no speech, or at about 10 s.
4. A soft voice is raised to a normal level, and Moonshine, through sherpa-onnx, turns the audio into text on the TV.
5. An app that asked receives the text as its speech result. Otherwise it is typed through LG's input service, sent to Kodi's keyboard through Kodi's remote control on this TV (port 9090), or sent to YouTube as a search.

## Taking over LG's service

A bind mount hides LG's program and Local Voice's service takes its name. Nothing in the system's folders changes. The swap lasts until a reboot, and Local Voice makes it again at each boot while turned on. Turning it off gives LG's service back.

## The orb

The orb is shown by a second small app, the card, `com.haywire.localvoice.card`, with a floating window that sits above other apps without taking focus. A package can hold only one app, so Local Voice carries the card's package inside its own, installs it when turned on, and removes it when turned off.

The card and the app's page get voice levels, ten a second, by subscribing to `getVoiceUiEvents` on the service. Only levels are sent, never audio.

## Running the recogniser

The sherpa-onnx build for 32-bit ARM needs a newer C library than the TV has, so Local Voice carries the C libraries of Ubuntu 22.04 and runs the recogniser through their own loader. Nothing else on the TV uses them. `lvengine`, a small program built from `native/lvengine.c`, keeps the model loaded and decodes each phrase sent to it over a pipe.
