# Naqsh

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Play it: https://ayamazohor-ux.github.io/naqsh/

Name a mood, a place or a memory, and watch an AI draw a henna medallion for it stroke by stroke, with a remark about each one. You can pause, change the speed, ask for more and save a PNG. A sample plays without signing in.

## How it uses Pollinations

The model chooses every stroke: its shape, position, size, width and how often it repeats. The page draws each stroke along its path and repeats it around the circle.

Players sign in with the `<polli-connect>` button and pay from their own balance. Every request uses `openai/gpt-5.4-nano`, which runs on quest credit.

## Run it

There is no build step. Serve the folder with `python3 -m http.server 8000` and open it. The page is in English and Arabic.

Made for [Pollinations quest #23937](https://github.com/pollinations/pollinations/issues/23937).
