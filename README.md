# PNG Callout Maker

Create outline shapes with a transparent background, then copy the result as a PNG or download it. Paste it anywhere: Google Sheets, Slides, Docs, screenshots or anything else.

I made it because Google Sheets won't let you insert a shape unless you draw it in the Drawing tool.

## Features

- Shapes: rectangle, rounded rectangle, ellipse, arrow, numbered circle, underline, cross
- Line colour and width, fill colour and opacity, corner radius, size, rotation
- Solid, dashed, dotted or no outline (for highlight blocks)
- Arrows with one or two heads and adjustable head size
- Numbered circles that count up after each copy
- Size in cells: make the image exactly cover a block of spreadsheet cells
- Type exact values or drag the sliders
- Lock aspect ratio and rotation presets
- Export at 1x, 2x or 3x
- Keyboard shortcuts: 1 to 7 pick a shape, Ctrl/Cmd+C copies the PNG
- Remembers your settings in the browser, with a reset button
- Copy PNG to the clipboard or download the file
- Light, dark and auto theme
- Runs in the browser. Nothing is uploaded.
- Built to meet WCAG 2.2 AA: keyboard access, screen reader labels, contrast and reflow

## Run locally

It is a single static file. Open `index.html` in a browser.

## Deploy

Import the repository into Vercel. No build settings are needed.

## Notes

A PNG is a fixed grid of pixels, so resizing it after pasting also scales the line width. Set the final size in the tool and export at 1x to avoid resizing.
