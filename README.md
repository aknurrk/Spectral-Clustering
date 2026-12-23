# Finding clusters in concentric circles

Imagine two rings of points with the same center. If you assign each point to its nearest cluster center, you can easily cut both rings in half. How can you keep each ring together?

I started with ten points on each ring and built a graph that connects nearby points. Spectral clustering uses those connections to find groups. The [notebook](Spectral%20Clustering.ipynb) walks through three versions of the graph Laplacian, then applies the same idea to image segmentation.

## Try it

Open the notebook in Jupyter with NumPy, Matplotlib, seaborn, scikit-learn and scikit-image. Start with the circles and compare the labels with k-means. The final section needs `20170423_140149_eighth_resolution.png` in the working directory. You can run the circles example without it.
