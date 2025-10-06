## Vanilla Autoencoder

----

### Overview

This project implements a **vanilla autoencoder** using **TensorFlow/Keras** to reconstruct handwritten digits from the **MNIST dataset**.
An autoencoder is a type of neural network trained to compress input data into a low-dimensional latent space (encoding) and then reconstruct it back (decoding).

This notebook demonstrates:

* Data preprocessing and normalization of MNIST images
* Construction of encoder and decoder networks
* Training of the autoencoder for image reconstruction
* Visualization of reconstructed images vs. originals

---

### Project Structure

```
vanilla_autoencoder.ipynb   # Jupyter notebook containing the full implementation
```

---

### Requirements

To run the notebook, install the following dependencies:

```bash
pip install tensorflow numpy matplotlib scikit-learn
```

Optional (for Jupyter):

```bash
pip install jupyter
```

---

### Model Architecture

**Encoder**

* Input: Flattened MNIST image (784 features)
* Dense layer with 128 neurons (ReLU)
* Dense layer with 64 neurons (ReLU)
* Dense latent layer with 32 neurons (ReLU)

**Decoder**

* Mirrors the encoder structure, expanding back to 784 output neurons with sigmoid activation to reconstruct the image.

---

### Training Details

* **Dataset:** MNIST (60,000 training images, 10,000 test images)
* **Loss function:** Mean Squared Error (MSE)
* **Optimizer:** Adam
* **Normalization:** All pixel values scaled to `[0, 1]`
* **Input shape:** (784,)
* **Epochs:** Typically trained for ~50 epochs (can be tuned)

---

### Results

After training, the notebook visualizes:

* Original vs reconstructed images
* Loss curves over epochs
* Comparison of reconstruction quality for different digits

visualization:

Original : 1st Row
Reconstructed : 2nd Row

![Orignal vs Reconstructed images](image.png)

---

### How to Run

1. Clone or download the repository.
2. Install dependencies.
3. Open the notebook:

   ```bash
   jupyter notebook vanilla_autoencoder.ipynb
   ```
4. Run all cells sequentially.

---

### Key Concepts

* **Autoencoder:** Neural network trained to reconstruct its input.
* **Latent Space:** The compressed representation capturing essential features.
* **Unsupervised Learning:** The model learns without explicit labels.

---

### Possible Extensions

* Add convolutional layers (Convolutional Autoencoder)
* Use denoising (Denoising Autoencoder)
* Visualize latent space with t-SNE
* Train on other datasets (e.g., Fashion-MNIST)

---

### License

This project is open source and available under the **MIT License**.
