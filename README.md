# Line Detection on Paper

Detects straight lines drawn on a sheet of paper in a live webcam feed, draws them on screen, and draws a center line halfway between them. It's the kind of lane-centering logic a small robot could use to follow a path.

## How it works

For every frame from the webcam:

1. **Filter** (`filter.py`). Convert to grayscale, apply a Gaussian blur to reduce noise, threshold to black and white, and run Canny edge detection.
2. **Mask** (`filter.py`). Keep only edges inside a fixed rectangle (the region of interest) so the background is ignored. The rectangle is drawn in white so you can line the paper up with it.
3. **Detect lines** (`olines.py`). Run the probabilistic Hough Line Transform (`cv2.HoughLinesP`) to find line segments.
4. **Remove duplicates** (`olines.py`). Hough often finds several segments along the same line, so any segment whose endpoints are within 60 pixels of an already accepted line is skipped.
5. **Draw** (`olines.py`). Draw each detected line in blue. If at least two lines are found, average their endpoints and draw the center line in red.

Press **q** to quit.

## Running it

```bash
pip install opencv-python numpy
python main.py
```

You'll need a webcam. For good results, the paper should fill the whole white rectangle on screen.

## Project structure

| File | What it does |
|---|---|
| `main.py` | Webcam loop: filter, mask, detect, draw, display |
| `filter.py` | Image filtering and region-of-interest mask |
| `olines.py` | Line detection, duplicate removal, and center line |

## Tools

Python, OpenCV, NumPy

## Sources

- [OpenCV Hough Line Transform tutorial](https://docs.opencv.org/3.4/d9/db0/tutorial_hough_lines.html): used for lines 6–10 of `filter.py` and line 6 of `olines.py`
- [Masking pixels outside a rectangle (Stack Overflow)](https://stackoverflow.com/questions/11492214/opencv-via-python-is-there-a-fast-way-to-zero-pixels-outside-a-set-of-rectangle): used for lines 12–16 of `filter.py`

## Related projects

- [CurvedLines](https://github.com/RishithaM15/CurvedLines): the same idea extended to curved lines
