# Brushstroke

Watch a Pollinations text model paint a picture stroke by stroke. Enter a prompt; the model returns an ordered list of brush strokes as JSON, and the canvas draws them one after another. You can then take the brush and add strokes of your own.

Built for Pollinations quest **#23937** (Watch an AI paint by hand).

## Run

Open `index.html` in a modern browser. No build or server needed. Sign in with **Polli Connect** first; painting requests go through `gen.pollinations.ai` using your own Pollinations balance.

If a request fails, the page shows the error and a **Try again** button instead of falling back to another endpoint.

## Controls

- **Paint it** — ask the model for a stroke list and watch it paint.
- **Paint again** — repaint the same prompt with a fresh sequence of strokes.
- **Your brush** — choose a color and width, then drag on the canvas to add your own strokes.
- Resizing the window keeps the painting intact and redraws it to fit.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)
