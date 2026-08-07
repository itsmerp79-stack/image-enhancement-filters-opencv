## image-enhancement-filters-opencv
## Aim
To implement filters for smoothing and sharpening the images in the spatial domain.

## Software Required:
Anaconda – Python 3.7
## Algorithm
## Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

## Step 2:
Read the input image (e.g., image.jpg).

## Step 3:
Convert the image from BGR to RGB format for display.

## Step 4:
Apply Averaging Filter using cv2.blur().

## Step 5:
Apply Weighted Averaging Filter using a custom kernel with cv2.filter2D().

## Step 6:
Apply Gaussian Filter using cv2.GaussianBlur().

## Step 7:
Apply Median Filter using cv2.medianBlur().

## Step 8:
Apply Laplacian Sharpening using Kernel with cv2.filter2D().

## Step 9:
Convert image to grayscale and apply Laplacian Operator using cv2.Laplacian().

## Step 10:
Display all filtered images using a grid layout for comparison.


## PROGRAM
1. Smoothing Filters
i) Using Averaging Filter
```
import cv2
import matplotlib.pyplot as plt
import numpy as np
image1=cv2.imread("img0.jpg")
image2=cv2.cvtColor(image1,cv2.COLOR_BGR2RGB)
kernel=np.ones((11,11),np.float32)/169
image3=cv2.filter2D(image2,-1,kernel)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Average Filter Image")
plt.axis("off")
plt.show()

ii) Using Weighted Averaging Filter

kernel1=np.array([[1,2,1],[2,4,2],[1,2,1]])/16
image3=cv2.filter2D(image2,-1,kernel1)
plt.imshow(image3)
plt.title("Weighted Average Filter Image")
plt.axis("off")
plt.show()
iii) Using Gaussian Filter

gaussian_blur=cv2.GaussianBlur(image2,(33,33),0,0)
plt.imshow(gaussian_blur)
plt.title("Gaussian Blur")
plt.axis("off")
plt.show()
iv)Using Median Filter

median=cv2.medianBlur(image2,13)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(median)
plt.title("Median Blur")
plt.axis("off")
plt.show()
2. Sharpening Filters
i) Using Laplacian Linear Kernal

kernel2=np.array([[-1,-1,-1],[2,-2,1],[2,1,-1]])
image3=cv2.filter2D(image2,-1,kernel2)
plt.figure(figsize=(9,9))
plt.subplot(1,2,1)
plt.imshow(image2)
plt.title("Original Image")
plt.axis("off")
plt.subplot(1,2,2)
plt.imshow(image3)
plt.title("Laplacian Kernel")
plt.axis("off")
plt.show()
ii) Using Laplacian Operator

laplacian=cv2.Laplacian(image2,cv2.CV_64F)
plt.imshow(laplacian)
plt.title("Laplacian Operator")
plt.axis("off")
plt.show()
```
## Output
<img width="328" height="243" alt="image" src="https://github.com/user-attachments/assets/3f5af795-ee85-4cd9-a97f-2f0c3544b658" />
<img width="330" height="245" alt="image" src="https://github.com/user-attachments/assets/b6e2e7db-1c39-4045-9b51-da4359b4e988" />
<img width="290" height="192" alt="image" src="https://github.com/user-attachments/assets/a226d214-d354-46a6-81db-4b24c47f83e9" />
<img width="250" height="190" alt="image" src="https://github.com/user-attachments/assets/15339cef-68c0-4a98-a9b4-6446d5d557ca" />
<img width="340" height="258" alt="image" src="https://github.com/user-attachments/assets/fc195120-029f-4f96-9b25-2d1195addb0d" />
<img width="251" height="205" alt="image" src="https://github.com/user-attachments/assets/747ffd3e-dab3-4fe7-9e45-6421621b7a96" />
<img width="251" height="198" alt="image" src="https://github.com/user-attachments/assets/48902e98-dc93-4f4a-8ad2-e4d506db2017" />

## Result
Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.





