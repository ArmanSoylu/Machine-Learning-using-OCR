# OCR on an unusual object

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)

A quick test of two OCR engines on photos of an object that carries short words such as "TOP" and "DOWN".

| Script | Engine | Approach |
|---|---|---|
| [`easyocr.py`](easyocr.py) | EasyOCR (deep learning) | Reads the photo directly, limited to the letters `TOPDWN` |
| [`tesseract.py`](tesseract.py) | Tesseract | Converts the photo to grayscale first, no letter limit |

## The idea worth keeping

When the possible words are known, an **allowlist** helps a lot. EasyOCR can then only answer with T, O, P, D, W and N, so it cannot confuse an `O` with a `0`.

## Evaluation

There is no measured comparison yet. The photos and outputs are not in the repository, so no accuracy can be given. A fair test would need:

- a small set of labeled photos with different angles and lighting
- the same letter limit for both engines (Tesseract: `-c tessedit_char_whitelist=TOPDWN`)
- the share of correctly read words, and the time per image

## Run it

Both files are exports of Google Colab notebooks and contain Colab commands (`!pip`, `!apt`), so they do not run as normal Python scripts. Copy the code into a Colab notebook, upload a photo and change the image path.

To run them locally, remove the `!` lines, install the packages yourself, and rename `easyocr.py`. With its current name, `import easyocr` would import the script instead of the library.
