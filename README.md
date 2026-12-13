# Repertoire

A guitar practice tracker: a list of the songs you are learning, with their chords and how far along you
are with each one.

**Live demo:** https://raphaelx564.github.io/Guitar_Progression/

<!-- Screenshot: save it as screenshot.png, then remove the comment marks around the next line -->
<!-- ![Repertoire](screenshot.png) -->

## Features

- Add, edit and remove songs: title, artist, key, capo, tuning, chords and playing style (solo,
  strumming or both)
- Artist autocomplete from the songs already in the list
- Six progress levels, from *Queued* to *Polished*, set with a slider and shown as a dot on a small
  fretboard drawing
- Filter by artist and by progress; the list is sorted by progress
- Saved in the browser (`localStorage`): no account and no server. Each browser keeps its own list
- Layout adapts to phone screens

## Run it

Open the live demo, or open `index.html` in a browser. There is nothing to install or build.

## Files

- `index.html`: the complete app in one file: HTML, CSS and plain JavaScript, no framework or libraries
- `repertoire.jsx`: the same app as a React component (hooks). Storage sits behind a small data-access
  object (`songRepo`), so the backend can be changed without touching the UI. It reads and writes
  through an async `window.storage` key-value API, which a normal browser does not provide: it needs a
  host that supplies one, or a small adapter to `localStorage`

## Tech

HTML, CSS (custom properties, media queries), vanilla JavaScript (DOM, SVG, `localStorage`), React.
Fonts: Barlow, Barlow Condensed and JetBrains Mono from Google Fonts.
