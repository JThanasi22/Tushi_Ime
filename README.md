# Tushi Ime

Tushi Ime is a personalized Valentine's Day website. The interface is in Albanian.

The site opens on a proposal page. A Yes answer opens a second page with a photo, a countdown to the next 14 February, and a call button. When the countdown ends, the page shows a celebration animation and a QR code.

A hosted copy is available at [https://jthanasi22.github.io/Tushi_Ime/](https://jthanasi22.github.io/Tushi_Ime/).

## Features

- Two static pages: the proposal page (`index.html`) and the confirmation page (`yes.html`)
- Albanian copy throughout the interface
- Animated heart background
- Heart-shaped photos and short videos that fall across the screen, drawn on canvas
- Falling media limited to eight items at a time, with video frames rendered at 30 frames per second
- A No button that moves to a new position and cycles through Albanian messages
- A Yes button that plays a heart animation and opens the confirmation page
- A live countdown to the next Valentine's Day (14 February at midnight, local time)
- A telephone link on the confirmation page
- A QR code and celebration animation after the countdown reaches zero
- Layout that adapts to smaller screens

## Tech stack

- HTML
- CSS
- Vanilla JavaScript
- Canvas API for heart-shaped photo and video frames
- [QRCode.js](https://github.com/soldair/node-qrcode) 1.5.3, loaded from jsDelivr on the confirmation page

## Run locally

1. Clone the repository:

```bash
git clone https://github.com/JThanasi22/Tushi_Ime.git
cd Tushi_Ime
```

2. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

The confirmation page loads QRCode.js from a CDN, so QR generation needs a network connection. If the library fails to load, the page falls back to an online QR image service.

## Project structure

```
Tushi_Ime/
├── index.html       Proposal page
├── yes.html         Confirmation page with countdown
├── style.css        Layout, animation, and responsive styles
├── script.js        Hearts, falling media, and button behavior
├── countdown.js     Countdown, QR code, and celebration animation
└── assets/          Photos and videos used on the pages
```
