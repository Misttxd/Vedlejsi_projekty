# Phaser Game

A simple 2D arcade game in Phaser 3 with a tilemap, item collection, an enemy, and PWA support.

## Functionality Description
- The player moves using the keyboard or by clicking/tapping the target location.
- After being collected, the item moves to a new random location.
- The enemy moves around the map and resets the score on contact.
- The game saves the best score to the browser's local storage.
- A service worker and manifest enable offline mode and installation as a PWA.

## Running

The game should be run through a local web server so that the service worker works.

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
