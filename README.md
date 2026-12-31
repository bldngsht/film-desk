# Film desk

Direct a film the way you would in a screening room, not in a chat window. Giving an agent film direction by chat means going back and forth: describe the moment, wait, watch, describe it again. With Film desk you run through the film and leave your pointers and critique as you watch, on the exact frame they are about.

It is two local web pages. On one you change a film's timing, words and look, or write and draw notes on a finished video; on the other you drag a sequence's clips and sounds to show how it should be cut. The agent reads what you did from plain files.

![Notes drawn on a video](pictures/notes.png)

![The timeline](pictures/timeline.png)

## Download

Get the zip from the [latest release](../../releases/latest).

## What you need

- [Node.js](https://nodejs.org/) 24 or newer. There is nothing else to install.
- For video files, `ffprobe` (part of [ffmpeg](https://ffmpeg.org/)) on your PATH, so frame steps match the film. Without it the page assumes 30 frames a second and says so.

## Start

Unpack the zip and open a terminal in the folder `film-desk-0.1.0`. Each line starts one page; open the address it prints, and stop it with Ctrl+C.

```
node film-desk/desk.mjs film-desk/sample
node film-desk/desk.mjs film-desk-timeline/sample/film.mp4
node film-desk-timeline/timeline.mjs film-desk-timeline/sample/harbour.sequence.json
```

1. A sample film drawn by a program: drag its blocks and sliders, edit its lines, lock what must stay.
2. A sample video: press T to write a note, N to draw one on the frame.
3. A sample sequence: drag a bar, or an end of it, and write a note on it.

Give the path of your own film, video or sequence file instead to work on that. If a port is taken, add `--port` and another number.

## What the agent reads

- **A film made as a program**: `desk.json` in the film's folder. `node film-desk/desk.mjs diff <film folder>` lists what you changed, and `check` fails if something you locked was changed.
- **A video**: `<video>.notes.json` beside it, with a picture of the frame for each note. `node film-desk/desk.mjs notes <video>` lists the open notes, and `note-done <video> <id> "<reply>"` answers one.
- **A sequence**: `<name>.timeline-changes.md` beside the sequence file, with every changed clip's old and new times and your notes.

The formats are in the two `README.md` files in the zip.

## Limits

- The timeline renders nothing: it writes down the changes, and the picture stays the film's as it is.
- A film made as a program needs a small page that can draw any moment on request. `film-desk/README.md` says how.
- A video plays only if your browser can play it. H.264 MP4 and WebM work; ProRes does not.
- Both pages answer on your own computer only and have no password.

## License

Free to use, for personal and commercial work. All rights reserved, no redistribution: see [LICENSE.md](LICENSE.md).
