# PNG Callout Maker

Make outline shapes with a transparent background, then copy them as a PNG or download them. Paste them anywhere: Google Sheets, Slides, Docs, screenshots or anything else.

**Use it here: https://png-callout-maker.vercel.app**

I made it because Google Sheets won't let you insert a shape unless you draw it in the Drawing tool.

## How to use

1. Pick a shape.
2. Set the line, size and fill.
3. Select Copy PNG and paste it where you need it, or select Download PNG.

For Google Sheets, use Size in cells to make the image exactly cover a block of cells. After pasting, drag the image so its top-left corner sits on the top-left corner of the first cell.

## Features

- Shapes: rectangle (with optional rounded corners), ellipse, arrow, numbered circle, underline, cross
- Line colour, width and style: solid, dashed, dotted, or no outline for highlight blocks
- Fill colour and opacity, with quick 0%, 30%, 50% and 100% buttons
- Arrows with the head on the left, the right or both ends, an adjustable head size, and direction buttons to point them any way
- Numbered circles that count up after each copy or download (1, 2, 3 or A, B, C)
- Size in cells: makes the PNG exactly the size of a block of spreadsheet cells, and stays fitted when you change the line
- Drag the sliders or type exact values
- Lock aspect ratio
- Export at 1x, 2x or 3x
- Copy the PNG to the clipboard or download the file
- Keyboard shortcuts: 1 to 6 pick a shape and Ctrl/Cmd+C copies the PNG. They can be turned off.
- Each shape remembers its own settings in your browser, and Reset this shape puts only that shape back to its defaults
- Light, dark and auto theme
- Runs in your browser. Nothing is uploaded.
- Built to meet WCAG 2.2 AA: keyboard access, screen reader labels and descriptions, contrast, and layouts that work from 320 pixels wide

## Run locally

It is a single static file with no build step. Open `index.html` in a browser.

## Deploy

Import the repository into Vercel, or any static host. No build settings are needed.

## Notes

A PNG is a fixed grid of pixels, so resizing it after pasting also scales the line width, and dragging a side handle stretches it unevenly. Set the final size in the tool before copying. Size in cells does this for spreadsheets. If you must resize after pasting, drag a corner handle.
