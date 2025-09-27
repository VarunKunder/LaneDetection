# Lane Detection Project

This project detects lane lines on a road from a video using **Python**, **OpenCV**, and **NumPy**. It is designed for beginners, so even team members with minimal programming experience can run it.

---

## What This Project Does
1. Reads a video of a road (e.g., `test2.mp4`).
2. Converts each frame to grayscale to simplify the image.
3. Applies Gaussian blur to reduce noise.
4. Detects edges in the frame using the **Canny edge detector**.
5. Focuses on the road area (Region of Interest) to ignore irrelevant parts.
6. Detects lines using the **Hough Transform**.
7. Highlights lane lines on the original video and displays the result.

The output is a video with blue lane lines drawn over the road.

---

## Requirements

You need **Python 3.x** installed. You also need two libraries:

- **OpenCV**: For image and video processing.
- **NumPy**: For numerical calculations.

Install them using this command:

```bash
pip install opencv-python numpy
