# 🧭 Practical Work: K-Nearest Neighbors (KNN) Classification

> **Duration:** 60 minutes
> **Level:** Beginner to intermediate (students who know basic Python)
> **You need:** A computer with internet, Python 3.9+ (or Google Colab / Jupyter). **No camera is needed.**

---

## 🎯 Goals

By the end of this lesson you will be able to:

1. Explain in your own words how KNN makes a decision;
2. Calculate distances and classify a point **by hand**;
3. Train a KNN model with **scikit-learn** and measure its accuracy;
4. Choose a good value of **K**;
5. Classify **real images** (handwritten digits and pictures you download from the internet).

---

## ⏱️ Time Plan

| Time | Stage | What happens |
|---|---|---|
| 0–5 min | Introduction | Short theory + setup |
| 5–13 min | Task 1 | KNN by hand: "Fruit or Vegetable?" |
| 13–23 min | Task 2 | First model with scikit-learn (Iris flowers) |
| 23–33 min | Task 3 | Finding the best K |
| 33–45 min | Task 4 | Recognising handwritten digits |
| 45–58 min | Task 5 | Mini-project: classify images from the internet |
| 58–60 min | Wrap-up | Reflection questions |

---

## 📚 Short Theory (5 minutes)

**KNN (K-Nearest Neighbors)** is one of the simplest machine learning algorithms.

> 💡 *"Tell me who your neighbours are, and I will tell you who you are."*

To classify a new object, KNN:

1. Measures the **distance** from the new object to every object in the training data;
2. Picks the **K closest** ones (the "neighbours");
3. Lets them **vote** — the most common class wins.

```
        ●  ●                     ● = class A
     ●    ●       ▲              ▲ = class B
        ★     ▲                  ★ = new point
          ▲     ▲
   K = 3 → nearest: ●, ●, ▲  →  ★ is class A
```

**Euclidean distance** between points (x₁, y₁) and (x₂, y₂):

$$d = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}$$

Important facts:

- KNN does **no real training** — it simply remembers the data ("lazy learner");
- **K** is chosen by you (a *hyperparameter*);
- Features should be on a similar **scale**, otherwise one feature dominates the distance.

### ⚙️ Setup

Install the libraries (skip this in Google Colab — they are already installed):

```bash
pip install scikit-learn matplotlib numpy pillow
```

---

## 📝 Task 1. KNN by Hand: "Fruit or Vegetable?" (8 minutes)

Each food is described by two features on a scale from 1 to 10: **sweetness** and **crunchiness**.

| # | Food | Sweetness | Crunchiness | Class |
|---|---|---|---|---|
| 1 | Apple | 9 | 8 | Fruit 🍎 |
| 2 | Banana | 10 | 1 | Fruit 🍌 |
| 3 | Grape | 8 | 3 | Fruit 🍇 |
| 4 | Carrot | 4 | 10 | Vegetable 🥕 |
| 5 | Cucumber | 2 | 8 | Vegetable 🥒 |
| 6 | Lettuce | 1 | 5 | Vegetable 🥬 |

A new food arrives: **Tomato 🍅 — sweetness 5, crunchiness 5.**

**Your job (on paper or in a notebook):**

1. Calculate the Euclidean distance from the tomato to each of the 6 foods. Fill in the table:

   | # | Food | Distance to tomato |
   |---|---|---|
   | 1 | Apple | |
   | 2 | Banana | |
   | 3 | Grape | |
   | 4 | Carrot | |
   | 5 | Cucumber | |
   | 6 | Lettuce | |

2. Sort the foods by distance.
3. What class does KNN predict for the tomato with **K = 1**? With **K = 3**? With **K = 5**?
4. Now check your work with Python:

```python
import numpy as np

foods = np.array([[9, 8], [10, 1], [8, 3], [4, 10], [2, 8], [1, 5]])
names = ["Apple", "Banana", "Grape", "Carrot", "Cucumber", "Lettuce"]
labels = ["Fruit", "Fruit", "Fruit", "Vegetable", "Vegetable", "Vegetable"]
tomato = np.array([5, 5])

distances = np.sqrt(((foods - tomato) ** 2).sum(axis=1))
for i in np.argsort(distances):
    print(f"{names[i]:10s} {labels[i]:10s} distance = {distances[i]:.2f}")
```

❓ **Question:** Why is it a good idea to choose an **odd** number for K when there are two classes?

---

## 📝 Task 2. Your First KNN Model: Iris Flowers (10 minutes)

The **Iris** dataset contains 150 flowers of 3 species. Each flower has 4 measurements (petal and sepal length and width). It is built into scikit-learn, so nothing needs to be downloaded.

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

# 1. Load the data
iris = load_iris()
X, y = iris.data, iris.target
print("Features:", iris.feature_names)
print("Classes: ", iris.target_names)
print("Data shape:", X.shape)

# 2. Split into training (80%) and test (20%) data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# 3. Create and "train" the model
knn = KNeighborsClassifier(n_neighbors=3)
knn.fit(X_train, y_train)

# 4. Predict and evaluate
y_pred = knn.predict(X_test)
print("Accuracy:", accuracy_score(y_test, y_pred))

# 5. Classify a brand-new flower
new_flower = [[5.0, 3.4, 1.5, 0.2]]
print("New flower is:", iris.target_names[knn.predict(new_flower)[0]])
```

**Your job:**

1. Run the code and write down the accuracy.
2. Change the measurements of `new_flower` so that the model predicts **virginica**. Write down the values you used.
3. Change `random_state=42` to three other numbers. Does the accuracy change? Write down all results.

❓ **Question:** Why do we test the model on data it has **not** seen during training?

---

## 📝 Task 3. Finding the Best K (10 minutes)

Which K is the best? Let's test many values and draw a graph.

```python
import matplotlib.pyplot as plt
from sklearn.datasets import load_wine
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.preprocessing import StandardScaler

# Wine dataset: 178 wines, 13 chemical features, 3 classes
X, y = load_wine(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=0, stratify=y
)

scale = False   # ← try True later!
if scale:
    scaler = StandardScaler()
    X_train = scaler.fit_transform(X_train)
    X_test = scaler.transform(X_test)

k_values = range(1, 31)
train_acc, test_acc = [], []
for k in k_values:
    knn = KNeighborsClassifier(n_neighbors=k).fit(X_train, y_train)
    train_acc.append(knn.score(X_train, y_train))
    test_acc.append(knn.score(X_test, y_test))

plt.plot(k_values, train_acc, "o-", label="Train accuracy")
plt.plot(k_values, test_acc, "s-", label="Test accuracy")
plt.xlabel("K (number of neighbours)")
plt.ylabel("Accuracy")
plt.title(f"Choosing K (scaled = {scale})")
plt.legend()
plt.grid(True)
plt.show()
```

**Your job:**

1. Run the code with `scale = False`. Which K gives the highest **test** accuracy? Write it down.
2. Look at **K = 1**. Why is the train accuracy so high there?
3. Change to `scale = True` and run again. Compare the two graphs. What changed?
4. Fill in the table:

   | | Best K | Best test accuracy |
   |---|---|---|
   | Without scaling | | |
   | With scaling | | |

❓ **Question:** Why does scaling matter so much for KNN? (Hint: one wine feature, *proline*, has values in the hundreds and thousands, while others are smaller than 1.)

---

## 📝 Task 4. Recognising Handwritten Digits (12 minutes)

Now we work with **real images**! The `digits` dataset contains 1797 small pictures (8×8 pixels) of handwritten digits 0–9. Each image is turned into a list of 64 numbers (pixel brightness), and KNN compares those lists.

```python
import matplotlib.pyplot as plt
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score, ConfusionMatrixDisplay

digits = load_digits()
X, y = digits.data, digits.target

# Look at the first 10 images
fig, axes = plt.subplots(1, 10, figsize=(12, 2))
for ax, img, label in zip(axes, digits.images, digits.target):
    ax.imshow(img, cmap="gray_r")
    ax.set_title(label)
    ax.axis("off")
plt.show()

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=1, stratify=y
)

knn = KNeighborsClassifier(n_neighbors=3)
knn.fit(X_train, y_train)
y_pred = knn.predict(X_test)
print("Accuracy:", accuracy_score(y_test, y_pred))

# Which digits get confused with each other?
ConfusionMatrixDisplay.from_predictions(y_test, y_pred)
plt.show()

# Show the mistakes
wrong = (y_pred != y_test).nonzero()[0]
print("Number of mistakes:", len(wrong))
fig, axes = plt.subplots(1, min(8, len(wrong)), figsize=(12, 2), squeeze=False)
for ax, i in zip(axes[0], wrong):
    ax.imshow(X_test[i].reshape(8, 8), cmap="gray_r")
    ax.set_title(f"true {y_test[i]} / pred {y_pred[i]}")
    ax.axis("off")
plt.show()
```

**Your job:**

1. Run the code. What is the accuracy? How many images were classified wrongly?
2. Look at the **confusion matrix**. Which pair of digits is confused most often?
3. Look at the wrong images. Would **you** recognise them correctly? Why might KNN fail on them?
4. Try `n_neighbors=1`, `5` and `15`. Which works best here?

❓ **Question:** Each image is a point in a space with how many dimensions? What does "distance between two images" mean here?

---

## 📝 Task 5. Mini-Project: Classify Images from the Internet (13 minutes)

Build your own image classifier using pictures you **download from the internet**.

### Step 1. Collect images (5 minutes)

Choose **2 or 3 classes that have clearly different colours**. Ideas:

- 🍋 lemons vs 🍓 strawberries vs 🥝 kiwis
- 🌅 sunset vs 🌲 forest vs 🌊 sea
- 🚒 fire truck vs 🚕 taxi vs 🚓 police car

Download **8–10 images per class** (use Google Images, Bing Images, Pixabay, Unsplash, etc.) and **3–4 extra images** for testing. Create this folder structure next to your Python file:

```
my_images/
├── train/
│   ├── lemon/         ← 8–10 lemon pictures
│   ├── strawberry/    ← 8–10 strawberry pictures
│   └── kiwi/          ← 8–10 kiwi pictures
└── test/              ← 3–4 new pictures of any of these classes
```

> 💡 JPG and PNG files both work. The folder names become the class names.

### Step 2. Run the classifier (5 minutes)

The computer cannot compare photos of different sizes directly, so we turn every image into a **colour histogram**: how many red, green and blue pixels of each brightness it has. Then KNN compares the histograms.

```python
from pathlib import Path
import numpy as np
import matplotlib.pyplot as plt
from PIL import Image
from sklearn.neighbors import KNeighborsClassifier

DATA = Path("my_images")
BINS = 8   # number of brightness levels per colour channel

def image_to_features(path):
    """Turn an image into a colour histogram (a list of numbers)."""
    img = Image.open(path).convert("RGB").resize((64, 64))
    pixels = np.array(img)
    features = []
    for channel in range(3):  # R, G, B
        hist, _ = np.histogram(pixels[:, :, channel], bins=BINS, range=(0, 256))
        features.extend(hist / hist.sum())
    return features

def is_image(p):
    return p.suffix.lower() in {".jpg", ".jpeg", ".png", ".webp", ".bmp"}

# Load training images
X, y = [], []
for class_dir in sorted((DATA / "train").iterdir()):
    if class_dir.is_dir():
        for path in class_dir.iterdir():
            if is_image(path):
                X.append(image_to_features(path))
                y.append(class_dir.name)
print(f"Loaded {len(X)} training images, classes: {sorted(set(y))}")

knn = KNeighborsClassifier(n_neighbors=3)
knn.fit(X, y)

# Classify the test images
test_files = [p for p in sorted((DATA / "test").iterdir()) if is_image(p)]
fig, axes = plt.subplots(1, len(test_files), figsize=(4 * len(test_files), 4), squeeze=False)
for ax, path in zip(axes[0], test_files):
    features = [image_to_features(path)]
    label = knn.predict(features)[0]
    confidence = knn.predict_proba(features).max()
    ax.imshow(Image.open(path).convert("RGB"))
    ax.set_title(f"{label} ({confidence:.0%})")
    ax.axis("off")
plt.show()
```

### Step 3. Experiment (3 minutes)

1. How many test images were classified correctly? Write down the results in a table:

   | Test image | Real class | Predicted class | Correct? |
   |---|---|---|---|
   | | | | |

2. Find a "tricky" image (for example, a **green** lemon or a strawberry on a **yellow** plate). What does the model predict? Why?
3. Change `BINS` to 4 and to 16. Does the result change?

❓ **Question:** Our model only looks at **colours**, not shapes. Name two classes that this model would **not** be able to tell apart, and explain why.

---

## 🧠 Wrap-up: Reflection Questions (2 minutes)

1. Describe the KNN algorithm in three simple steps.
2. What happens if K is too small? What happens if K is too large?
3. Why is KNN called a "lazy" algorithm?
4. Why can KNN become slow when the training dataset has millions of examples?
5. Name one real-life problem where you could use KNN.

---

## ⭐ Bonus Challenges (for fast students)

- In Task 4, use `KNeighborsClassifier(n_neighbors=3, weights="distance")`. Does accuracy improve? What does this option do?
- In Task 3, try `metric="manhattan"` instead of the default Euclidean distance. Compare the results.
- In Task 5, add a fourth class and collect more images. Does accuracy go up or down?
