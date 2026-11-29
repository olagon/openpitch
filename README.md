# OpenPitch

A free voice trainer that runs in your browser. Breathe, find your range, and sing along with falling notes. Everything is saved on your own device.

**Try it:** https://olagon.github.io/openpitch/

## What's in it

- **Monitor**: live pitch, a cent meter, a scrolling pitch graph, and a reference piano (C2 to C6).
- **Breath**: seven guided patterns (box breathing, 4-7-8, low belly breath, hiss ladder, lip trill sirens, straw hum, staccato "Ha"), plus a mic-timed sustain test.
- **Sing**: notes fall toward a keyboard; when one reaches the line, sing it and hold it. Your voice shows as a dot, green when you're in tune. *Wait for me* pauses the song until you find each note, and *♪ Melody* plays the tune as you go (tap to turn it off or on any time). Includes four warm-ups and twelve public-domain songs, from Mary Had a Little Lamb to Silent Night, Hawaiʻi Ponoʻī and Aloha ʻOe. Songs move to fit your saved range, and any octave counts.
- **Range**: a two-step test that saves your lowest and highest notes and fits warm-ups and songs to your voice.
- **Progress**: day streak, a 14-day activity strip, accuracy trend, best sustain, songs sung, and full history. Export and import JSON to move between phone and computer.

## Privacy

No accounts, no cookies, no server. Audio is analyzed in the page with Web Audio and never recorded or sent anywhere. Progress lives in your browser's `localStorage`.

## Songs and copyright

Every song is in the public domain. The Hawaiʻi Ponoʻī and Aloha ʻOe melodies were transcribed from Henri Berger's 1884 *Mele Hawaii* songbook (Internet Archive, `melehawaii00berg`). The others are traditional tunes or 18th–19th century works with public-domain words.

## Run it locally

It's one HTML file. Serve the folder and open it (the mic needs `localhost` or HTTPS):

```bash
python3 -m http.server 8765
```

## License

MIT. See [LICENSE](LICENSE).
