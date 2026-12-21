# Computer vision experiments

One script finds shapes in a picture. The other compares a face with a collection of labeled photos. Both use images on your computer. The example below creates a square and a circle so you can try the shape detector without a photo.

## Setup

Use Python 3 in a virtual environment. Install NumPy and the OpenCV package that includes `cv2.face`.

```sh
python -m pip install numpy opencv-contrib-python
```

Run the commands below from the repository root. The filenames contain spaces and have no `.py` extension, so keep the quotes.

## [Smart Question Paper](./Smart%20Question%20Paper)

The script finds dark shapes on a light background, prints their areas, centers and predicted shapes, and displays the outlines in a desktop window.

To make a test image, run this snippet in Python.

```python
import cv2
import numpy as np

image = np.full((240, 480, 3), 255, dtype=np.uint8)
cv2.rectangle(image, (40, 60), (160, 180), (0, 0, 0), -1)
cv2.circle(image, (340, 120), 60, (0, 0, 0), -1)
cv2.imwrite("contours.png", image)
```

In the script, replace the line that loads the image with `image = cv2.imread("contours.png")`. Then run the script in a terminal.

```sh
python "Smart Question Paper"
```

Look for a green outline around the square and a red outline around the circle. Press any key in the image window to close it. The detector uses a fixed brightness threshold, so touching shapes and uneven lighting can affect the result.

## [Photo Face Attendance](./Photo%20Face%20Attendance)

This prototype trains an OpenCV LBPH face recognizer on each run. It compares a reference image with a labeled collection and prints the closest folder label and distance.

1. Set `dataset_path` in the script to a local directory with one subfolder per person. Place cropped face images in each subfolder.
2. Set `reference_image_path` to a separate cropped image.
3. Run the script from the repository root.

```sh
python "Photo Face Attendance"
```

The output labels the distance as `Confidence`. Lower values indicate a closer match. The script has no threshold for rejecting unknown people and does not record attendance. Use images you have permission to process and keep them outside the repository.
