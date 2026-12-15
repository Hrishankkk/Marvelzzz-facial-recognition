# Marvels Finder 🦸

A browser-based face recognition app that identifies Marvel characters in an image you upload. Built for **Microsoft Engage 2022** with HTML, CSS, JavaScript and [face-api.js](https://github.com/justadudewhohacks/face-api.js).

![Project roadmap](Presentation.jpg)

## Features

- Upload an image and preview it on the page
- Detect multiple faces in a single picture
- Draw a box around each face with the character's name and match distance
- Label faces without a close enough match as `unknown`
- Run detection and recognition entirely in the browser, so your image is never uploaded to a server

## Recognised characters

Black Widow, Captain America, Captain Marvel, Hawkeye, Jim Rhodes, Thor and Tony Stark

## Tech stack

- HTML5, CSS3, JavaScript
- face-api.js (SSD MobileNet v1, 68-point face landmarks, face recognition network)
- Bootstrap 5

## How it works

1. The three face-api.js models are loaded from `/models`.
2. Two reference images per character are fetched and turned into face descriptors.
3. When you click the button, each face in your image gets its own descriptor.
4. Each descriptor is compared with the references using Euclidean distance. A distance of 0.6 or more is labelled `unknown`. Lower numbers mean closer matches.

## Getting started

### Prerequisites

- A modern web browser
- A local web server, such as the VS Code Live Server extension or Python
- An internet connection (for reference images, Bootstrap and fonts)

### Run locally

```bash
git clone https://github.com/<your-username>/marvels-finder.git
cd marvels-finder
python -m http.server 5500
```

Then open `http://localhost:5500`. Opening `index.html` directly from disk will not work, because the browser blocks loading the model files.

## Usage

1. Wait a few seconds for the models and reference images to load.
2. Click **Choose File** and select an image.
3. Click the yellow button next to it to run recognition.

If you choose a file before loading finishes and nothing appears, select it again.

## Project structure

```
marvels-finder/
├── labeled_images/     # Character images and background (assests/bg.jpeg)
├── models/             # face-api.js model weights
├── test_images/        # Sample images to try
├── face-api.min.js
├── index.html
├── script.js
├── style.css
├── Presentation.jpg
└── README.md
```

## Future improvements

- Show a loading indicator while models load
- Give the button a clearer label, such as "Identify"
- Add more characters and more reference images per character
- Keep box alignment accurate across screen sizes
- Add live webcam recognition

## Demo

▶️ [Watch the demo video](<add-your-video-link>)

## Acknowledgements

- [face-api.js](https://github.com/justadudewhohacks/face-api.js) by Vincent Mühler
- Reference images from [WebDevSimplified/Face-Recognition-JavaScript](https://github.com/WebDevSimplified/Face-Recognition-JavaScript)

## Author

**Hrishank**
