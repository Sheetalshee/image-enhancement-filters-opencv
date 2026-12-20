# Image Smoothing and Sharpening Using OpenCV

## Aim

To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

---

## The program performs the following operations:

- Read and display an input image  
- Apply Averaging filter  
- Apply Weighted Averaging filter  
- Apply Gaussian filter  
- Apply Median filter  
- Apply Laplacian sharpening using kernel  
- Apply Laplacian operator  
- Display all outputs for comparison  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image (e.g., `image.jpg`).

### Step 3:
Convert the image from BGR to RGB format for display.

### Step 4:
Apply Averaging Filter using `cv2.blur()`.

### Step 5:
Apply Weighted Averaging Filter using a custom kernel with `cv2.filter2D()`.

### Step 6:
Apply Gaussian Filter using `cv2.GaussianBlur()`.

### Step 7:
Apply Median Filter using `cv2.medianBlur()`.

### Step 8:
Apply Laplacian Sharpening using Kernel with `cv2.filter2D()`.

### Step 9:
Convert image to grayscale and apply Laplacian Operator using `cv2.Laplacian()`.

### Step 10:
Display all filtered images using a grid layout for comparison.
--- 

## Program

---

##  Developed By

- **Name: Jabez S**
- **Register No: 212223040070**

---
### 1. Averaging Filter

### 1. Averaging Filter
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(sharpened)
plt.title("Laplacian Sharpening")
plt.axis('off')

plt.show()

```
### 2. Weighted Averaging Filter

```

import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('image2.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Define Weighted Kernel
kernel = np.array([[1, 2, 1],
                   [2, 4, 2],
                   [1, 2, 1]], dtype=np.float32) / 16

# Apply Weighted Averaging
weighted = cv2.filter2D(img, -1, kernel)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(weighted)
plt.title("Weighted Averaging Filter")
plt.axis('off')

plt.show()

```
### 3. Gaussian Filter
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('image2.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Apply Gaussian Filter
gaussian = cv2.GaussianBlur(img, (5, 5), 0)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(gaussian)
plt.title("Gaussian Filter")
plt.axis('off')

plt.show()

```

### 4. Median Filter
```

import cv2
import matplotlib.pyplot as plt

img = cv2.imread('image2.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Apply Median Filter
median = cv2.medianBlur(img, 5)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(median)
plt.title("Median Filter")
plt.axis('off')

plt.show()

```

### 5. Laplacian Sharpening Using Kernel

```

import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('image2.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

# Define Laplacian Kernel
kernel = np.array([[0, -1, 0],
                   [-1, 5, -1],
                   [0, -1, 0]])

# Apply Laplacian Sharpening
sharpened = cv2.filter2D(img, -1, kernel)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(sharpened)
plt.title("Laplacian Sharpening")
plt.axis('off')

plt.show()

```


### 6. Laplacian Operator

```

import cv2
import matplotlib.pyplot as plt

img = cv2.imread('image2.jpg', cv2.IMREAD_GRAYSCALE)

# Apply Laplacian Operator
laplacian = cv2.Laplacian(img, cv2.CV_64F)

# Convert to absolute values
laplacian = cv2.convertScaleAbs(laplacian)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title("Original Grayscale Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(laplacian, cmap='gray')
plt.title("Laplacian Operator")
plt.axis('off')

plt.show()

```



##  Output

### Smoothing Filters

- Averaging filter produces blurred image  
<img width="735" height="362" alt="image" src="https://github.com/user-attachments/assets/a69ad626-89cb-4d6f-ba6e-936ce6209ff5" />


- Weighted averaging provides smoother result with less distortion
<img width="740" height="370" alt="image" src="https://github.com/user-attachments/assets/e7106d13-a6b1-4288-b675-9237a19227e4" />


- Gaussian filter preserves edges better while reducing noise  
<img width="747" height="363" alt="image" src="https://github.com/user-attachments/assets/27c4e15b-7e87-4558-8c5f-357715ef85a2" />


- Median filter removes salt-and-pepper noise effectively  
<img width="756" height="365" alt="image" src="https://github.com/user-attachments/assets/138f2c3e-aa3c-4cce-93dc-5b317b733f90" />



###  Sharpening Filters

- Laplacian kernel enhances edges and fine details  
<img width="747" height="367" alt="image" src="https://github.com/user-attachments/assets/bf9684ad-ce55-4416-9416-aacb98ba17b9" />


- Laplacian operator detects edges clearly in grayscale  
<img width="762" height="362" alt="image" src="https://github.com/user-attachments/assets/71468239-0ab1-4469-b1ee-f040ddea5f17" />

---

##  Result

Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.

The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction.
