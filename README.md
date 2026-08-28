# Exp.No : 7 Record-HOUGH TRANSFORM 
# Name : JISHNUPRIYAN S
# Reg.no : 212223240061
# Edge-Linking-using-Hough-Transformm
# Aim:
To write a Python program to detect the lines using Hough Transform.

# Software Required:
Anaconda - Python 3.7

# Algorithm:
## Step1:
Import all the necessary modules for the program.

## Step2:
Load a image using imread() from cv2 module.

## Step3:
Convert the image to grayscale.

## Step4:
Using Canny operator from cv2,detect the edges of the image.

## Step5:
Using the HoughLinesP(),detect line co-ordinates for every points in the images.Using For loop,draw the lines on the found co-ordinates.Display the image.


# Program : 
```py

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Load the image using imread() from cv2 module
image = cv2.imread('l.jpeg')  # Replace 'image.jpg' with your image path

# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

# Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150
# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')


# Draw detected lines on the original image

for line in lines:
    x1, y1, x2, y2 = line
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)

plt.figure(figsize=(10, 6))
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Detected Lines")
plt.axis('off')
plt.show()




```

# Output
## Input image and grayscale image
<img width="307" height="498" alt="Screenshot 2026-08-27 132450" src="https://github.com/user-attachments/assets/5e5f58da-ebdd-4257-b4e3-64a85c63c2a6" />
<img width="286" height="506" alt="Screenshot 2026-08-27 132456" src="https://github.com/user-attachments/assets/c62d301b-d074-44ab-9c0f-bba5c7bb9786" />



## Canny Edge detector output

<img width="277" height="502" alt="Screenshot 2026-08-27 132504" src="https://github.com/user-attachments/assets/6c08cfbd-1420-4978-9025-53690bddf29a" />


## Display the result of Hough transform

<img width="290" height="507" alt="Screenshot 2026-08-27 132512" src="https://github.com/user-attachments/assets/72a18182-3aff-4c9c-b825-7521f173fc5d" />




# Result :
The edges and significant lines in the given image were successfully detected using the Canny Edge Detector and Hough Transform.
