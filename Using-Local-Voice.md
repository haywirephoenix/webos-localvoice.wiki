# Using Local Voice

## The microphone button

By default, hold the remote's microphone button, speak, and let go. The microphone stays closed until the button has been held for a quarter of a second, so a stray press does nothing. While you hold it, it listens until you let go, however quietly you speak, for up to about 10 seconds.

**Microphone button** on the app's page changes this:

| Setting | What the button does |
|---|---|
| **Hold** (default) | Listens while held |
| **Click or Hold** | Holding works as above. A quick press also listens, until you pause for 1.2 s, and gives up after 7 s with no speech |
| **None** | Nothing. Apps' own microphone buttons still work |

Pressing the button while a phrase is being listened to or recognised cancels it, and nothing is typed. Keep holding that press to start a new phrase straight away.

## Where the words go

- **A selected text box:** the words are typed in, followed by Enter. A toast shows **Listening** instead of the card, because any new window would close the on-screen keyboard and the box could no longer take text.
- **Kodi:** it draws its own keyboard, so Local Voice types into it through Kodi's remote control and leaves it open, so you can check the words before choosing Done. In Kodi, turn on **Settings > Services > Control > Allow remote control from applications on this system**. The keyboard must be open.
- **YouTube:** its search box is not a real text box, so Local Voice starts a search. YouTube reloads to do this.
- **An app's own microphone button,** such as YouTube's: the words go to that app as its speech result, one phrase per press.
- **Anywhere else:** the card shows the words and says no text box is selected.

## The card

An orb at the bottom of the screen shows what voice is doing, over whatever app is open, without taking focus from it.

- **Listening:** the orb rests until your voice reaches the speech level, then follows how loud it is.
- **Recognising:** the orb turns to its thinking look.
- **Heard:** your words, as the orb shrinks away.
- **A problem:** such as **Nothing heard**.

The orb is [AI-Orb](https://github.com/weeeha/AI-Orb) by Nick Vyhouski (weeeha), an audio-reactive orb for voice interfaces, under the MIT licence. Thank you! Local Voice uses a plain-JavaScript build of it, from the `local-voice` branch of [haywirephoenix/AI-Orb](https://github.com/haywirephoenix/AI-Orb/tree/local-voice), so that it runs on webOS 5's browser engine.

## The app's page

- **Turn on / Turn off:** replaces LG's voice service with Local Voice, or gives it back.
- **Microphone button:** see above.
- **Speech models:** see [[Speech models]].
- **Try it:** a level meter, with a mark at the speech level, and a box that shows your words without bringing up the keyboard.
- **Set up microphone:** your next phrase sets the speech level. Hold the button, wait two seconds, say a sentence in your normal voice and let go. The level is set halfway between the room and your voice.
- **- and +:** change the speech level by about a tenth. A lower level picks up a quieter voice. It goes from 10 to 3000, and starts at 150.
- **Debug log:** see [[Privacy and logging]].
- **Compatibility:** sends an anonymous report of how Local Voice works on this TV. Tick what's true and press **Send**; the form closes by itself once it's sent. One report per version. What it holds is in [[Privacy and logging]].

Use the arrow keys to move between buttons and OK to press one.
