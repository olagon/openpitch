# OpenPitch

A free voice trainer that runs in your browser. Breathe, match pitch, find your range, and sing real songs. Everything is saved on your own device.

**Try it:** https://olagon.github.io/openpitch/

## What's in it

- **Monitor**: live pitch, a cent meter, a scrolling pitch graph, and a reference piano (C2 to C6).
- **Breath**: seven guided patterns (box breathing, 4-7-8, low belly breath, hiss ladder, lip trill sirens, straw hum, staccato "Ha"), plus a mic-timed sustain test.
- **Trainer**: hold-to-match pitch drills, from single notes to five-note scales and intervals.
- **Songs**: Hawaiʻi Ponoʻī with lyrics and tap-to-play chords in any key, plus easy singer-songwriter songs (John Mayer, Jack Johnson, IZ, and more) with key, tempo, a warm-up in the song's key, and a link to the recording.
- **Range**: a two-step test that saves your lowest and highest notes and tunes your drills to them.
- **Progress**: day streak, a 14-day activity strip, accuracy trend, best sustain, songs sung, and full history. Export and import JSON to move between phone and computer.

## Privacy

No accounts, no cookies, no server. Audio is analyzed in the page with Web Audio and never recorded or sent anywhere. Progress lives in your browser's `localStorage`.

## Songs and copyright

Hawaiʻi Ponoʻī (words by King Kalākaua, music by Henri Berger, 1874) is in the public domain, so its lyrics and chords are included. The other songs are under copyright, so the app shows only key, tempo, and practice tips, and links out to the official recordings.

## Run it locally

It's one HTML file. Serve the folder and open it (the mic needs `localhost` or HTTPS):

```bash
python3 -m http.server 8765
```

## License

MIT. See [LICENSE](LICENSE).
