# 🔍 Object Counting on Images Using BFS

A lightweight, classical computer vision tool that counts distinct objects in images using **image thresholding** and **Breadth-First Search (BFS)**. No neural networks. No training data. No GPU required.

---

## 📌 Why This Project Exists

Object counting is a classic problem in computer vision. When most people hear "object detection," they immediately think of deep learning — YOLOv8, Faster R-CNN, or similar heavy models. But for many real-world scenarios, that's enormous overkill.

This project was built to answer a simple question:

> **Can we count objects in images accurately, using only classical algorithms — zero machine learning?**

The answer is yes — and the approach is faster, lighter, and more interpretable than any neural network for the right class of problems.

---

## ❌ Why Not Machine Learning?

Here's why ML was intentionally avoided for this use case:

| Concern | ML Approach | This Approach |
|---|---|---|
| **Setup complexity** | Requires model download, CUDA, dependencies | Just Python + OpenCV |
| **Training data** | Needs labeled datasets | None required |
| **Compute** | GPU often needed | Runs on any CPU |
| **Interpretability** | Black box | Fully transparent |
| **Latency** | Slower inference | Near-instant |
| **Overkill?** | Yes, for simple segmented images | No — tailored to the problem |

Machine learning shines when objects are complex, overlapping, or need semantic understanding (e.g., "is this a cat or a dog?"). But when objects are visually distinct blobs on a contrasting background — like cells, coins, particles, or printed shapes — classical methods work brilliantly and are far more practical.

---

## ⚙️ How It Works

The pipeline has three clear stages:

### 1. Grayscale Conversion
The input image is converted from BGR to grayscale using OpenCV. Color information is unnecessary for shape-based counting.

### 2. Binary Thresholding
A threshold value (default: `125`) is applied to create a binary image — pixels above the threshold become white (`255`), the rest become black (`0`). Each white "island" represents a potential object.

### 3. BFS-Based Connected Component Counting
The algorithm scans every pixel. When it finds an unvisited white pixel, it launches a **BFS** from that pixel, marking all 8-directionally connected white pixels as visited. Each BFS call = one distinct object. The total count of BFS calls = the number of objects in the image.

```
Image → Grayscale → Binary Threshold → BFS Flood Fill → Count
```

This is essentially **connected component labeling**, implemented from scratch using a queue.

---

## 🚀 Getting Started

### Requirements

```bash
pip install opencv-python numpy matplotlib
```

### Usage

```python
from object_counter import ObjectCounter

obj = ObjectCounter(threshold=125, file_path='path/to/your/images/')
counts = obj.counter()

print(counts)  # e.g., [3, 5, 2, 7] — one count per image
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `threshold` | `int` | `125` | Pixel intensity cutoff for binarization (0–255) |
| `file_path` | `str` | `''` | Path to directory containing images |

### Supported Formats
`.png`, `.jpg`, `.jpeg`

---

## 📁 Project Structure

```
bfs-object-counter/
│
├── object_counting_with_bfs.ipynb   # Main notebook with full implementation
└── README.md
```

---

## 📊 Output

For each image, the tool:
- Displays a side-by-side plot of the **binary (thresholded) image** and the **original image** with the detected count overlaid
- Saves a high-resolution output image (`*_counted.jpeg`) to the same folder
- Returns a list of counts for all processed images

---

## 🧠 The Algorithm (BFS Deep Dive)

The BFS explores **8-connected neighbors** (horizontal, vertical, and diagonal), which means objects with diagonal edges are correctly treated as single connected components.

```python
paths = [(0,1),(0,-1),(1,0),(-1,0),(1,1),(1,-1),(-1,-1),(-1,1)]
```

This is equivalent to the **flood fill** algorithm used in MS Paint, or the **island counting** problem common in algorithm interviews — applied directly to image data.

**Time Complexity:** O(M × N) where M and N are image dimensions — each pixel is visited at most once.

**Space Complexity:** O(M × N) for the visited matrix.

---

## 🎯 Best Use Cases

This tool works best when:
- Objects are **well-separated** or have clear boundaries after thresholding
- The **background contrast** with objects is significant
- Images are relatively **clean** (low noise)
- You need a **fast, dependency-light** solution

Examples: counting colonies in a petri dish, coins on a flat surface, geometric shapes, printed characters, particles, or bubbles.

---

## ⚠️ Limitations

- Touching or overlapping objects may be counted as one
- Poor lighting or low contrast can affect thresholding accuracy
- Noisy images may produce false positives (can be mitigated by adjusting threshold)
- Not suitable for counting objects that require semantic understanding (e.g., people in a crowd)

---
