# ECE 285 — Generative Models

Coursework implementations of three generative modeling approaches: variational autoencoders, generative adversarial networks, and diffusion models.

## Homework

| Assignment | Model | Dataset | Notebook |
| --- | --- | --- | --- |
| Homework 1 | Variational Autoencoder (VAE) | Chest X-ray images | [Notebook](ece285_homework1.ipynb) |
| Homework 2 | Deep Convolutional GAN (DCGAN) | WikiArt | [Notebook](ece285_homework2.ipynb) |
| Homework 3 | Denoising Diffusion Probabilistic Model (DDPM) | Histopathology images | [Notebook](ece285_homework3.ipynb) |

## Homework 3 Results

The [ddpm_results](ddpm_results/) directory contains the trained model, training checkpoint, evaluation samples, loss histories, experiment configuration and results, and visualizations from the DDPM experiment.

The DDPM uses a time-conditioned U-Net trained for 100 epochs on 5,179 histopathology images at 64 × 64 resolution, with 1,000 diffusion timesteps.

| Generated samples | Training loss |
| --- | --- |
| ![Generated samples](ddpm_results/generated_samples.png) | ![Training loss](ddpm_results/training_loss.png) |

## Running the notebooks

Open the corresponding `.ipynb` file in Google Colab or Jupyter Notebook. Follow the dataset setup and dependency instructions in each notebook. A GPU is recommended for training.

Standalone experiment artifacts are included for Homework 3; Homework 1 and Homework 2 are provided as notebooks.
