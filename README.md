# Air harp

Draw glowing strings in midair with your hands, then pluck them. The longer the string, the lower the note.

**[Play it in your browser](https://sudarshan076.github.io/air-harp/)** (about a 15 MB download)

![Five glowing strings vibrating and throwing sparks](docs/screenshot.jpg)

Everything runs in your browser. The camera picture never leaves your computer.

## Play it

| To | With your hands | With a mouse |
| --- | --- | --- |
| Draw a string | Pinch thumb and index finger on both hands, pull apart, let go | Drag across empty space |
| Play it | Flick your index finger through it | Move across it |
| Change its pitch | Pinch one end and move it | Drag one end |
| Remove it | Shrink it to almost nothing and let go | The same |

Keys: <kbd>Z</kbd> undo, <kbd>C</kbd> clear, <kbd>H</kbd> hide hands, <kbd>F</kbd> full screen.

## Run it locally

You need Node.js 20 or newer.

```sh
npm install
npm start
```

Then open <http://localhost:8080>. Run the tests with `npm test`.

## Credits

Inspired by an air harp by [@sonicdeadhorse](https://www.instagram.com/reel/Df6dCTnMZkX/). This version shares no code with it. Hand tracking is by MediaPipe (Apache License 2.0). Air harp is under the [MIT License](LICENSE).
