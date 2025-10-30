## Canny_Edge_Detection

This project demonstrates the Canny Edge Detection algorithm using OpenCV in Python.
It detects edges in an image after applying preprocessing steps like grayscale conversion and image blurring for noise reduction.

# Overview

The Canny Edge Detector is one of the most popular and efficient edge detection techniques in computer vision.
It works through a multi-stage process:

1.Convert the image to grayscale

2.Apply Gaussian Blur to reduce noise

3.Compute image gradients

4.Apply non-maximum suppression to thin edges

5.Use double thresholding to identify strong and weak edges

6.Track edges by hysteresis

# Technologies Used

1.Python 3

2.OpenCV (cv2)

3.NumPy

4.Matplotlib (for visualization)

# Output
# Original Image:
![cat_img](https://github.com/user-attachments/assets/f7a0d817-05dd-45c9-ac40-62222593f596)

# Blurred Image:
<img width="619" height="258" alt="Screenshot 2025-10-30 161710" src="https://github.com/user-attachments/assets/fb687eef-1f00-4135-af7d-a6286ad38f6c" />

# Detected Edges (Canny Output):
<img width="618" height="263" alt="Screenshot 2025-10-30 161757" src="https://github.com/user-attachments/assets/480c043f-f4b9-4041-85a5-82ab51d05a88" />

# Author

Developed by Jesubalan A









