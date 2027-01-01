# Simple example of Image to text in the browser

A single web page that extracts text from images with [tesseract.js](https://github.com/naptha/tesseract.js). Images are processed in your browser and are not uploaded.

## Features

- Drag and drop or choose up to 5 images (JPG, PNG, WebP, BMP; 20 MiB each)
- 13 languages, with data loaded from [tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast) 4.1.0
- Confidence score for each image
- Copy the text or download it as `.txt`
- Light and dark modes

## Installation

You need Git, Node.js (with npm), Python 3 and a bash shell (Git Bash on Windows).

```bash
git clone -b browser-ocr https://github.com/tesseract-ocr/tessdoc.git
cd tessdoc
```

The library files in `ocr/lib` are already in the branch. To install or update them:

```bash
mkdir -p ocr/lib/core
tmp=$(mktemp -d)
npm install --prefix "$tmp" tesseract.js@7.0.0
cp "$tmp"/node_modules/tesseract.js/dist/{tesseract.min.js,worker.min.js} ocr/lib/
cp "$tmp"/node_modules/tesseract.js-core/*lstm* ocr/lib/core/
```

## Run locally

```bash
python -m http.server 8000
```

Open <http://localhost:8000/ocr/>. Use `python3` if `python` is not available. Opening `index.html` directly from disk will not work.

## Usage

1. Drop images onto the box, or click it to choose files.
2. Select the language of the text.
3. Click **Extract text**.
4. Check the result, then copy or download it.

The first run of a language needs an internet connection to download its data.

## Publish with GitHub Pages

1. Push the branch to your GitHub repository.
2. Open **Settings → Pages** and choose **Deploy from a branch**.
3. Select `browser-ocr` and `/ (root)`, then save.
4. Open `https://YOUR_USER.github.io/tessdoc/ocr/`.

## Add a language

Add an option to the `<select id="lang">` list in `index.html`. The value must match a file name in tessdata_fast without `.traineddata`:

```html
<option value="nld">Dutch</option>
```

## Troubleshooting

- **Could not read the text:** check your connection and that `ocr/lib` contains all the files.
- **Poor results:** use a sharp, upright image with good contrast, and select the correct language.
- **HEIC images:** convert them to JPG or PNG first.
