# How does Shazam hear a song in 3 seconds?

basically i was curious how Shazam actually works when you're in a loud room, so i made a little interactive page where you can mess around with the math yourself instead of reading a boring article about it.

## what's on the page

1. **strip the audio** - switch between messy raw audio and the few loud spikes Shazam actually keeps.

2. **constellation map toy** - click anywhere on the grid to drop or delete red dots (it plays real notes!), crank the cafe noise slider up to 100%, tweak the clip length (`1.5s` to `6.0s`), and try the mystery clip button to see if the scanner still gets it right.

3. **beat-tap hash maker** - tap out your own rhythm and watch it turn into `[pitch_A, pitch_B, time_gap]` tags live.

4. **vote spike histogram** - see why random background noise never beats the real song when all the matching pairs line up.

## how to run it

no installs, no backend, nothing fancy. just open **`orbital_slingshot.html`** in your browser and turn your volume up a bit so you can hear the notes.

## about the look

i went for an old-school dithered terminal zine vibe with hard shadows, monospace fonts, and simple spectrogram ticks instead of flashy glowing sci-fi stuff.

click any note on the grid to hear it. made for fun.