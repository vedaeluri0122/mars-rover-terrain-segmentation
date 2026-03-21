# 🚀 Mars Rover Terrain Segmentation

Deep learning-based semantic segmentation of Martian terrain using PyTorch and NASA AI4Mars dataset.

---

## 🧠 What This Project Does

* Takes real rover images from Mars
* Classifies each pixel into terrain types (sand, rocks, etc.)
* Enables autonomous navigation for planetary rovers

---

## ⚙️ Model

* DeepLabV3 (ResNet-50 backbone)
* Transfer learning
* Custom training on 6 terrain classes

---

## 📊 Results

* Validation Accuracy: ~56%
* mIoU: ~0.17–0.23

---

## 🖼️ Example Predictions

(Add your output screenshots here later)

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
```

Open:

```bash
terrain_segmentation.ipynb
```

---

## 🌌 Future Improvements

* Improve rock detection (class imbalance issue)
* Try UNet / SegFormer
* Real-time rover inference

---

## 🤝 Contributions

Open to collaboration in AI + space systems 🚀
