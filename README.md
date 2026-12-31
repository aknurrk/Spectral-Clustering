# Clustering points on two rings

The two rings have almost the same center. K-means splits the points by which center is closer, so each group can include points from both rings.

![K-means groups compared with the original two rings](figure.svg)

The left plot shows one run of k-means on the notebook’s 20 points. The right plot shows the original groups.

Spectral clustering starts by connecting nearby points. I compared three ways to turn those connections into clusters, then used the same idea to split an image into regions.

[Open the notebook](Spectral%20Clustering.ipynb)

The notebook uses NumPy, Matplotlib, seaborn, scikit-learn and scikit-image. Only the last section needs the image file `20170423_140149_eighth_resolution.png`.

## Why this approach?

Points on a ring can be close neighbors even when the center is far away. A graph of nearby points lets the algorithm follow each ring. I compared graph Laplacians and then explored how the neighborhood rule changes the result on two moons.

## Run the notebook

Use Python 3.12 in a fresh virtual environment.

```sh
git clone https://github.com/aknurrk/Spectral-Clustering.git
cd Spectral-Clustering
python -m pip install jupyterlab numpy matplotlib seaborn scikit-learn scikit-image
python -m jupyterlab "Spectral Clustering.ipynb"
```

Run through the two-moons example. The rings and moons are generated locally. Stop before the image-loading cell unless you have the original PNG, which is absent from this repository. The random samples and labels can vary between runs.
