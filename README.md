# Clustering points on two rings

The two rings have almost the same center. K-means splits the points by which center is closer, so each group can include points from both rings.

![K-means groups compared with the original two rings](figure.svg)

The left plot shows one run of k-means on the notebook’s 20 points. The right plot shows the original groups.

Spectral clustering starts by connecting nearby points. I compared three ways to turn those connections into clusters, then used the same idea to split an image into regions.

[Open the notebook](Spectral%20Clustering.ipynb)

The notebook uses NumPy, Matplotlib, seaborn, scikit-learn and scikit-image. Only the last section needs the image file `20170423_140149_eighth_resolution.png`.
